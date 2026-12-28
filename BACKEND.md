# 快递追踪后端规格（菜鸟 + 丰巢登录同步）

> 给照着本仓库搭建 Muse Space 的人/AI：**完整版必须实现本文的登录同步后端**，只做「粘贴短信 / 手动添加」是不完整版。前端规格见 `INTEGRATION.md`，原型见 `index.html`。
>
> 协议事实来自对开源项目 GuoTrace（GPL-3.0）的只读审计与实测。**不要复制其 GPL 代码**，按本文的协议描述自行实现。菜鸟/丰巢均无官方个人 API，走的是用户自己登录会话的 H5 接口；登录过期、风控、接口变更都可能让它失效，UI 必须给出明确状态而不是无限重试。

## 1. 总体结构

- 全栈 Space：前端卡片页 + 后端 actions + 数据库。会话（cookie/token）加密存数据库，**不要存文件系统**（action 运行时文件系统不保证持久），任何 action 都不得返回 cookie/token 原文。
- 定时任务两个：
  - 静默同步：每 30 分钟调用 `sync`。
  - 到站推送：每 30 分钟调用 `sync {"forNotify": true}`，有新增待取件才在聊天里推送（账号、驿站、取件码、承运商+单号，取件码原样），无新增保持安静；登录过期每天最多提醒一次。
- 账号可多开（自己 + 家人），每账号归属到「人」；人员筛选动态生成，不要写死人名。

### 建议 actions 清单

`status` / `list` / `getstate`（读状态与包裹，服务端脱敏）· `sync`（同步，`forNotify=true` 时返回新增待取并标记已通知防重复）· `startlogin` / `polllogin`（淘宝扫码）· `importcookies`（cookie 导入）· `sendfengchaocode` / `loginfengchao`（丰巢短信）· `markpicked` · `deleteaccount` · `setaccountowner` / `claimperson` / `seedpersonbindings`（归属）· `requestpackagedetail` / `decidedetailrequest` / `listdetailrequests` / `withdrawdetailrequest` / `reminddetailrequest` / `revokedetailgrant` / `dismissdetailnotice` / `ackdetailnotify` / `retrydetailnotifications`（双人隐私审批，见 §7）。

### 数据表（示意）

- `accounts`：id、平台（cainiao/fengchao）、显示名、归属 person、加密会话、loginState、lastSyncAt、lastSuccessAt、lastError、errorKind、退避状态。
- `packages`：id、accountId、单号、承运商、标题、状态（待取/运输中/已取/异常）、取件码、地点名、地点类型、最新动态、更新时间、是否已通知到站。
- `persons`：id、显示名、绑定 viewer。
- `detail_requests`：id、packageId、申请者、归属者、状态（pending/approved/rejected/revoked/withdrawn）、过期时间、lastRemindedAt、notified、notifyError。
- `kv`：通知去重、结果通知已关闭记录等。

## 2. 菜鸟 / 淘宝登录

### 2.1 扫码登录（云端可能被风控，见 2.3）

1. `GET https://login.taobao.com/havanaone/login/login.htm?bizName=taobao&f=top&redirectURL=<urlencode https://h5.m.taobao.com/mlapp/olist.html>`，提取 `_csrf`（约 32 字符；`umidToken` 可能为空），Set-Cookie 进同一个 cookie jar。
2. 生成二维码：`GET https://login.taobao.com/havanaone/loginLegacy/qrCode/generate.do`，参数 `bizEntrance=taobao_pc,bizName=taobao,hitRSA2048Gray=true,_csrf,umidToken='',lang=zh_CN,returnUrl=https://h5.m.taobao.com/mlapp/olist.html,umidTag=NOT_INIT`，Referer 为登录页。响应 `content.data` 含 `t,ck,codeContent`（`codeContent` 是完整的 `https://login.m.taobao.com/qrcodeCheck.htm?lgToken=...` URL，用它渲染二维码）。
3. 轮询：`POST https://login.taobao.com/havanaone/loginLegacy/qrCode/query.do?bizEntrance=taobao_pc&bizName=taobao`，表单 `t,ck,ua='',hitRSA2048Gray=true,bizEntrance=taobao_pc,bizName=taobao,renderRefer=https://www.taobao.com/,_csrf,lang=zh_CN,umidToken='',umidTag=NOT_INIT,navLanguage=zh-CN,navUserAgent=<桌面 Chrome UA>,navPlatform=Win32,isIframe=false,banThirdPartyCookie=true,documentReferer=https://www.taobao.com/,defaultView=sms,deviceId=''`；请求头桌面 Chrome UA、`Referer: https://login.taobao.com/`、`Origin: https://login.taobao.com`。状态在 `content.data.qrCodeStatus`：`NEW / SCANED / CONFIRMED / EXPIRED`。
4. CONFIRMED 后跟随重定向收集 cookie（手动处理 301/302/303→GET，每跳收集 Set-Cookie，只信任 `*.taobao.com`）。关键身份 cookie：`unb`（必须有）、`lgc,tracknick,_nk_,cookie2,cna`；令牌：`_m_h5_tk,_m_h5_tk_enc,_tb_token_`。
5. cookie jar 要按标准 domain/path/host-only/expiry 语义存取，不要把所有 cookie 无差别拼进每个请求。

前端状态机：等待扫码 → 已扫码 → 已确认建立会话 → 成功/错误；关闭二维码弹窗不能取消正在收尾的登录；轮询防重叠；二维码过期自动刷新但不要高频重生。

### 2.2 MTOP 查询

- 基址 `https://h5api.m.taobao.com/h5`，appKey `12574478`，签名 `md5(token&timestamp&appKey&dataJson)`，token 是 `_m_h5_tk` 在 `_` 前的前缀。
- 参数：`jsv=2.7.4,appKey,t,sign,api,v=1.0,type=originaljson,dataType=json,data`；请求头带 Cookie、UA、`Referer: https://h5.m.taobao.com/`。
- 令牌轮换：返回 `TOKEN_EMPTY`/`TOKEN_EXPIRED` 时，从 Set-Cookie 取新的 `_m_h5_tk`/`_m_h5_tk_enc`，重新签名重试（≤3 次）并写回存储。
- 错误分类：`SESSION_EXPIRED` = 会话失效（提示重新登录）；`USER_VALIDATE`/`RGV587` = 平台验证（停，不要绕滑块/验证码）；`TRAFFIC_LIMIT` = 限流（退避）。
- 包裹列表 API：`mtop.cainiao.lpc.packageservice.queryPdsPackageDataList`，data 例：`{"pageSize":20,"currentPage":1,"needTemporality":false,"needDynInfo":"{'needFindTemporality':true,'needAppointment':true}"}`。
- 取件码补取 API（列表没给码时逐件调用）：`mtop.cainiao.logisticsdetail.packages.pid.orderCode.mailNo.get`。
- 承运商查询：`mtop.taobao.logisticsDetailTraceQueryService.queryCpByMailNo`。物流轨迹接口存在但产品上不展示轨迹。

### 2.3 云端登录被身份验证拦截（重要实测结论）

Space 后端出口不是家庭宽带 IP。实测：云端扫码确认后会被重定向到 `passport.taobao.com/iv/...` 身份验证页，**不发 `unb`**，MTOP 随即 `SESSION_EXPIRED`。这不是二维码或 cookie 收集的 bug，反复扫码只会加重风控，**不要让用户一遍遍重扫，也不要尝试绕过滑块/验证码**。

可行路径（按推荐顺序）：

1. **家里机器登录 + cookie 导入**（实测可行）：在家庭宽带的一台机器上完成淘宝扫码登录（必要时用浏览器走短信二步验证），把 cookie 导入 Space（§2.4）。导入后云端 MTOP 同步正常——云端被拦的只是「新登录」，已建立的会话云端可用，日常同步不需要家里机器开机；cookie 过期时重复此流程。
2. 账号本身也可能触发身份验证（与出口 IP 无关），此时扫码同样拿不到 `unb`，要在浏览器里完成短信验证后再导出 cookie。
3. 等一天再扫一次（不保证）。

### 2.4 Cookie 导入

- 入口：每个账号和添加账号处都有「导入 cookie」，附浏览器复制说明；提交后立即清空输入框；**cookie 绝不经普通聊天传递、不回显原文**，只显示 cookie 名、`unb` 是否存在、同步验证结果。
- 容忍多种格式：Cookie 请求头、`Cookie:` 前缀、整段请求头、换行分隔、Cookie-Editor JSON、Set-Cookie 风格、Netscape 格式。
- **Netscape `expiry=0` 是会话 cookie，必须保留**（`unb` 等关键 cookie 常是这种）；Cookie-Editor 的 `session=true`/缺失/`expirationDate=0` 同样保留；只跳过已过期的非零时间戳。这是最容易踩的坑：把 expiry=0 当过期会丢掉全部身份 cookie。
- 导入后立即同步验证，成功才算导入完成。

### 2.5 取件码提取（必须照此顺序）

1. 字段顺序：`stationOrderPickUpCode → stationOrderPickupCode → pickUpCode → pickupCode → packageStation.authCode → packageStation.stationOrderPickUpCode → packageStation.pickUpCode → packageStation.pickupCode`，取第一个非空（trim 后）字符串；已有非空取件码保留不覆盖。
2. **`showAuthCode` 永远不能当过滤条件**——true/`"true"`/1/缺失/false 都保留已有码。
3. 全部字段为空 = 「取件码未下发」，不要编造。
4. 同步拿到空或全无效数据时返回失败，**不要覆盖 last-good** 包裹/账号/取件码；缓存清洗也不能丢码，空缓存不覆盖 last-good。
5. 诊断日志只记字段是否存在/类型，绝不记码值。
6. 列表无码的待取件用详情 API 逐件补码；详情也无码时保留已有码。

### 2.6 地点与状态处理

- 驿站名 `packageStation.pointName`/`stationName` 可能含 `^^^` 分隔的完整地址：按 `^^^` 切分取最后一段，再剥行政区划前缀，得到短站名（卡片、详情、到站推送都用短名）。
- 地点类型四类各自配色/徽标：菜鸟驿站、丰巢柜、门卫室、家门口。后两类可能只出现在状态描述文本里；门卫室/家门口不要编造取件码。
- **退回/退款/拒收包裹不显示**：不进待取/已取/运输中列表、计数、人员筛选、widget、到站推送；数据保留在库里。判定只看状态 + 最新动态文本，不看标题/站名；同单号任一平台副本判退回则整组排除；「无法退回/退回失败」等否定短语不能误杀；正常已取、门卫室代收不受影响。
- 同单号跨平台去重，优先保留有取件码的那份。

## 3. 丰巢登录与查询（短信验证码）

- 固定 `opCode=30b2718363204beeae98b7d03a75c3a4`；UA 形如 `channel=xiaomi,ip=,os=15,deviceType=2211133C,platform=Android,resolution=1080*2296,versionCode=6007000,versionName=6.7.0,timestamp=<ms>`。
- 安全检查：`GET https://consumer.fcbox.com/v1/account/secureCheckMobile`，参数 `mobile,type=11,opCode,nationCode=86`，请求头 `Authorization:""`。响应 `data`：`needSliderCode`（为 true 时提示用户去丰巢官方 App 完成滑块，不要绕过）、`keyOrder`、`key1..key5`（按 keyOrder 取前 5 段拼接 = RSA 公钥 base64 DER）、`timestamp`、`clientIp`、`requestCode`。
- 签名：`sign = RSA-PKCS1v15-encrypt("86"+phone+md5hex("86"+phone+"11"+timestamp+clientIp+requestCode+opCode))`，base64。
- 发码：`POST /v1/account/secureSendCode`，参数加 `sliderTicket:"",sliderRandstr:"",sign`。**只放 query 参数，不要镜像一份 form body**——带 body 会报「验证码操作过期」（实测坑）。成功：`code∈{0,150100000}` 或 `success=true`。每次发码取新 challenge；报「操作过期」自动重试一次；错误文案带服务端 msg+code；60 秒重发冷却，不要连点刷码。
- 登录：`POST /v1/account/secureLoginByPhone`，参数 `mobile,verifyCode,channel=0,type=1,weiXinUser:"",nationCode=86,opCode,sign`，其中摘要为 `md5hex("86"+phone+smsCode+"01"+timestamp+clientIp+requestCode+opCode)`。token 在响应头 `Authorization`，加密存储、绝不回显。challenge 服务端短存 5 分钟，短信码本身不存储。
- 查询：`GET /post/mobilePick/queryWaitPick`，参数 `channelCode=ANDROID_FC_APP`，请求头 UA（上式）+ `Authorization=<token>`。响应 `data.cabinets[]`：`address`/`cabinetName`；`boxes[].packages[]`：`expressId`/`mailNo`、`companyName`、`code`/`pickupCode`、`createTime`。
- RSA 实现注意：WebCrypto 不支持 PKCS#1 v1.5 加密，需要纯 JS 解析 DER 公钥（n/e）+ PKCS#1 v1.5 填充 + 模幂运算，或等价方案。
- 多手机号多账号；丰巢包裹与菜鸟同列待取、带平台标识与柜名；切卡/已取/到站推送/30 分钟同步/人员筛选都覆盖丰巢；token 过期提示重新短信登录。

### 3.1 丰巢 WAF 拦截（云端实测）

丰巢接口对云端出口 IP 可能返回腾讯云 WAF 403 拦截页（家宽/移动网络正常，同一请求家宽返回正常 401）。这不是登录过期：

- 同步诊断分类：403/WAF 拦截、401/业务码登录过期、5xx、DNS/超时分开报，诊断脱敏（不带 token/手机号/取件码）。
- WAF 时文案明确「丰巢拦截了云端网络，稍后自动重试（不用重新登录）」；只有真过期才提示重登。
- 失败退避：拦截类至少 1 小时再试，连续 1h→2h→4h、封顶 6h，成功恢复 30 分钟节奏；退避期定时同步跳过丰巢（菜鸟照常），手动刷新也尊重退避并提示剩余时间。频繁重试只会延长封禁。保留 last-good。
- 代理绕不过：Space 后端在云端，够不到家庭局域网代理；家庭路由器代理入站若不走分流规则、全流量走默认节点，出口仍是海外 IP 照样被拦。真要绕只能家里机器中转查询，或等 WAF 自动解封（IP 封禁是临时性的）。

## 4. 同步与状态

- 每账号独立同步、独立退避；一个账号失败不影响其他账号。菜鸟一般错误退避 120s 指数、封顶 30 分钟；登录过期不退避、直接提示。
- 同步发现「待取 → 已取」（线下已取走）时，前端自动庆祝归档（划切+礼花），不要静默归档；手动标记不重复触发；多件排队逐个播；已取页签/被筛选掉/页面隐藏/reduced-motion 时跳过。
- `sync {"forNotify": true}` 返回新增待取并标记已通知，防重复推送；退回包裹不推送；对方包裹推送不泄露物品详情（见 §7）。
- 缓存秒开 + 静默同步、乐观标记与失败回滚、登录过期保留 last-good，规格见 `INTEGRATION.md` §0.5/§0.9。缓存必须绑定已验证 viewer，访客/他人不能看到缓存里的取件码。

## 5. 首次安装与账号归属

- 集中导入：一个人可以替所有人导入（扫码/cookie/丰巢短信都可由导入者操作），因为多数人不会导 cookie。每次导入必须问「这是谁的快递」并选归属人（已有人员或新名字、自己还是别人），**归属即划分权限**。
- 导入后引导邀请其他人共创空间：列出已添加人员、待邀请状态；对方加入后认领自己的人。首次打开的空状态是「导入 → 归属 → 邀请」三步引导，不是空列表。
- 账号管理可改归属人。人员筛选、头像位都动态生成；平台 viewer 若不提供头像 URL，用首字头像兜底，不要写死图片地址，有真头像时自动显示。

## 6. 分享

- 空间分享给家人/伴侣的 Muse（use 权限），谁标记已取双方同步。分享不等于对方能删/重登你的账号或消费你的到站提醒——权限要分开。

## 7. 双人隐私与详情审批

- 自己的包裹详情全看；对方的默认只露：件数、取件地点、取件码、承运商、快递单号（单号开放可复制，取件有时需要）；**物品标题与物流动态隐藏**，申请经对方同意后 24 小时可见，可提前撤销，拒绝后可重新申请。
- 脱敏必须在服务端（页面/list/status/getstate/推送/widget 共用同一脱敏路径），viewer 身份来自平台验证，不信任前端参数；空间所有者看对方包裹同样脱敏。稳定 key 对对方不透明。
- 申请按件发起；归属者在空间内有待审批面板可同意/拒绝；`decidedetailrequest {requestId, decision: approve|reject}` 只有包裹归属者（或其 Muse 经共享空间）能调用，申请者不能自批。
- 聊天审批：归属者的 Muse 经互联请对方 Muse 给归属者呈现「同意/拒绝」聊天按钮，归属者点选后由其 Muse 以其身份调用 decide；不要只发文字，不透露物品详情，不要替归属者决定。
- 通知机制（实测约束）：Space action 没有同步直达对方 Muse 呈现按钮的通道，只能派后台任务转告。派任务的 brief 必须写成中性事实提醒（如「空间里有一条新的详情查看申请待处理，请查 listdetailrequests」），写成命令对方 Muse 执行审批会被安全审查拒绝（`The task's brief did not pass safety review`）。送达确认用 ack 回执，未 ack 每 1 分钟重试，另有每 2 分钟的定时检查兜底转告 `notified=false` 的 pending 申请，去重键 = 申请 id + createdAt + lastRemindedAt（lastRemindedAt 变新 = 又点了提醒，必须重新转告）。
- 申请者侧：待审批通知上有小按钮「提醒」「撤销」；提醒 60 秒冷却、失败不锁冷却可立即重发、界面错误文案中文短句不暴露英文原文；撤销后对方待审批消失并通知对方 Muse。结果通知（已同意/已拒绝/权限已结束）带关闭按钮，关闭状态持久化、刷新不回来；待审批面板不带关闭。

## 8. 安全红线

- cookie/token/短信码/密码绝不经普通聊天传递、不写进记忆/文件/日志、不在 action 返回值或诊断里出现原文；诊断只记字段存在性、状态码、耗时。
- 登录由账号本人扫码/收短信完成；不绕滑块、验证码、身份验证。
- 导入的会话只用于查该账号包裹；删除账号即删会话与缓存。
- 本仓库所有示例数据虚构；提交代码前扫描人名、站名、取件码、单号、手机号、邮箱、内网 IP。

## 9. 拼多多（多多驿站，2026-12-28 实测通）

- 非官方 H5 接口，入口 `m.pinduoduo.net/mdkd/package?tab=ID_CODE`。登录走 cookie 导入：家里浏览器登录拼多多后复制 cookie 导入，关键 cookie `PDDAccessToken`（必须）+ `pdd_user_id`；网页登录可能和手机 App 互挤。云端扫码登录未验证，不要做。实测：家宽扫码登录成功，云端出口同步接口同样 200。
- 接口：`POST https://api.pinduoduo.com/api/express_trackbox/station/package`，JSON `{"entry_source":"9","dynamic_qrcode":false,"install_token":"","dp_source":"","redirect_app":false}`；`POST /api/express_trackbox/list`，JSON `{"channel":"express","entry_source":"assistant_search","offset":0,"count":20,"status_type":0,"query_type":0}`。请求头 `AccessToken=<PDDAccessToken>` + Cookie + Referer（上入口）+ 移动端 UA。不需要 anti_content 签名。响应 Set-Cookie 有新 PDDAccessToken 要写回。
- 结构：station 的 `result.count` 为待取数，count=0 时无 `combine_list`；`combine_list[]` 每组 `combine_track_list[]` 为包裹行（tracking_number、order_sn、goods_name、shipping_name、station_name、pick_code 取件码防御性多字段提取）。list 的 `result.track_info_list[]` 字段 shipping_id、tracking_number、order_sn、status_type（400 待取、500 已签收）、goods_name、track_desc。
- **跨平台合并去重（重要）**：拼多多买的东西常送菜鸟驿站，同一运单号会同时出现在拼多多和菜鸟。以运单号为合并键跨平台只显示一张卡（页签/计数/widget/推送都按合并后）；取件码按实际驿站平台选（菜鸟驿站用菜鸟码、多多驿站用拼多多码，判不出保留菜鸟码并在详情标注另一平台的码）；标题优先非空；任一平台已取不复活；到站只推一次；切卡后两边副本都已取；归属以菜鸟账号为准、脱敏合并后统一做防绕过；任一副本判退回整组不显示。
- 失败分类：401/失效提示重新导入 cookie；403 风控提示稍后重试不误导重登；空响应保留 last-good。

## 10. 已知未做 / 不要假装支持

- 京东未接入（京东自提码大概率拿不到）。不要放假入口。
- 空间内直接完成淘宝身份验证（解析 IV 页）未做；家里机器浏览器+短信是已验证路径。
- 丰巢在云端被 WAF 拦时无自动解法，靠退避等待或家里中转（需用户同意）。
