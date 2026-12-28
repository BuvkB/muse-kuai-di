# 快递（kuai-di-2）共享元素转场与视觉重做 · 集成说明

配套文件：

| 文件 | 说明 |
|---|---|
| `index.html` | 单文件可运行原型（无网络请求、无外部依赖；内联 vendored 开源库并保留许可证） |
| `INTEGRATION.md` | 本文件：转场算法、参数表、开源选型、移植到 Space 的步骤、兜底 |
| `CODE-REVIEW.md` | 代码审查、性能/手势/状态/无障碍检查，以及 Space 现有代码优化清单 |
| `USER-NOTE.md` | 外部放入的补充说明（优先复用成熟开源组件），保持原样未改动 |

> 原型中所有账号、驿站名、地址、营业时间、取件码、快递单号均为**虚构 mock 数据**，不含任何真实取件码/单号/手机号；没有读取、修改或输出 `kuai-di-login/` 中的登录脚本、cookie、真实包裹数据。

> ⚠ **最新增量（第七轮）以 §0.14 为准**：修复真机切卡两半重影/歪斜/刀光错位（内层 clip + 外层 2D transform 分层、固定切线、更小张开与旋转、刀光贴切线）；其余规则以 §0.13（Toast `safe-area+22px`、手势阈值、手指进程切卡、同步自动庆祝）、§0.11、§0.6–§0.10 为准；§0.12 的 Toast 上移 92px 已撤销。
>
> ⚠ **第四轮规格以 §0.6–§0.10 为准**：蓝白配色与四类地点色、人员筛选改为 Floating UI 下拉并动态生成人员（不再写死小明/小满，默认 mock 仅小明 + 演示人员）、取件码提取与空同步保护、缓存 schema v3。§0.1 / §0.4 / §0.5 为前几轮历史记录，若与本轮冲突以本轮为准。

---

## 0. 本轮增补（第二轮：人员筛选 / 详情底部留白 / 切换竞态）

> 在上一轮单元素 FLIP（360ms）基础上增补，**没有推翻路线与参数**；以下逐项对应 Muse 回传移植时需要核对的改动。

### 0.1 人员筛选：全宽「胶囊分段 + 滑动色块」（历史·第二轮；已被 §0.7 下拉 + Floating UI 替代）

**旧版**：3 个独立小胶囊（全部/小明/小满），无计数、无滑块，不够醒目。**本轮**改为全宽三段式人员筛选条（`#filters.people`），位于页签下方、列表头之上。

DOM 结构（`index.html` 中 `#filters`）：

```html
<div class="people" id="filters" role="group" aria-label="按人员筛选" data-active="all">
  <span class="people-thumb" aria-hidden="true"></span>
  <button class="person-btn is-active" data-filter="all" aria-pressed="true" aria-label="全部，待取 3 件">
    <span>全部</span><span class="person-count"><number-flow id="filterCountAll"></number-flow></span>
  </button>
  <button class="person-btn" data-filter="fu" aria-pressed="false" aria-label="小明，待取 2 件">
    <span class="person-dot" style="--acct: var(--accent-fu)" aria-hidden="true"></span>
    <span>小明</span><span class="person-count"><number-flow id="filterCountFu"></number-flow></span>
  </button>
  <button class="person-btn" data-filter="mei" aria-pressed="false" aria-label="小满，待取 1 件">
    <span class="person-dot" style="--acct: var(--accent-mei)" aria-hidden="true"></span>
    <span>小满</span><span class="person-count"><number-flow id="filterCountMei"></number-flow></span>
  </button>
</div>
```

| 项 | 参数 / 做法 |
|---|---|
| 容器 `.people` | `display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); height:44px; padding:2px; margin-bottom:10px; border-radius:14px`；底色 `rgba(255,255,255,.62)` + 0.5px 内描边 + 极轻投影（与页签灰底区分层级） |
| 滑块 `.people-thumb` | `position:absolute; top:2px; left:2px; width:calc((100% - 4px)/3); height:40px; border-radius:12px`；`transform:translate3d(0 / 100% / 200%, 0, 0)` 对应 全部 / 小明 / 小满（由 `#filters[data-active]` 控制） |
| 滑块颜色（账号色） | 全部 `#1d1915`；小明 `#a84f2d`；小满 `#20695b`；白字对比度分别 17.47 / 5.50 / 6.50 |
| 滑块过渡 | `transition: transform 280ms var(--ease), background-color 220ms ease`；`will-change: transform`；色块移动用 transform，换人时的底色变化是 40px 小层背景色过渡（仅 1 个元素，不逐帧布局） |
| 按钮 `.person-btn` | 三等分、`height:40px`、`font-size:13.5px`、`font-weight:650`；`::after { inset:-2px 0 }` 把触控热区扩到 44px；非激活文字 `--ink-2`，激活纯白 |
| 账号圆点 `.person-dot` | 7px 左点，非激活显示账号色（小明 `#be5f3a` / 小满 `#2e7c6c`），激活变白（滑块本身已是该账号色） |
| 计数胶囊 `.person-count` | 高 20px、最小宽 21px、圆角 999、NumberFlow 滚动；非激活 `var(--fill)` 底 + `--ink-2` 字（约 5.8:1），激活 `rgba(0,0,0,.20)` 底 + 白字（小明 ≥6.9:1 / 小满 ≥7.7:1） |
| 筛选状态 | `state.filter ∈ {all, fu, mei}`；与 `state.tab`（pending/picked）正交；切换只改状态并 `renderAll({ animate:true })`，列表按 `account` 过滤，**菜鸟 + 丰巢合并**，再按当前页签取 `status` |
| 计数语义（与页签联动） | `facetCounts(state.tab)` 一次遍历 `parcels` 按账号累计：**待取页签下即各自待取件数**（全部 3 / 小明 2 / 小满 1）；切到 **已取页签** 自动 NumberFlow 滚为各自已取件数（全部 6 / 小明 3 / 小满 3），避免「已取 6 件但人员钮写 2」的歧义。如需 Space 固定只显示待取数，把 `facetCounts(state.tab)` 改成 `facetCounts('pending')` 即可（一行） |
| ARIA | 容器 `role=group aria-label="按人员筛选"`；按钮 `aria-pressed` + 每次 `renderMeta()` 更新 `aria-label`（如「小明，待取 2 件」/「小明，已取 3 件」）；焦点样式 `outline:2px solid var(--ink); outline-offset:2px` |
| 切页签联动 | 页签计数 `countPending / countPicked` 仍是「当前人员筛选后的件数」；摘要 `小明 · 待取 2 件 · 已取 3 件`；列表头 `小明 · 2 件待取`；人员计数是「当前页签 × 各人员」件数；三者都从同一 `parcels` 派生 |
| 持久性 | `state.filter` 不因切页签、划切标记、详情按钮标记、撤销、空状态跳转而重置；仅点击人员按钮才改变；点击当前已选人员直接 `return`（不重播动画） |
| 切换动效 | 人员滑块 280ms + 底色 220ms；页签滑块 280ms；人员/页签计数 NumberFlow 滚数；列表卡淡入 `listIn` 220ms（仅 opacity，见 0.3） |
| 空状态 | 选中人员且当前页签为空时：有待取→「小满没有待取件」+ 正文 + 若另一页签有件则「查看已取件」；某人员名下所有状态均无件→「小明还没有快递 / 名下的快递到站后，会出现在这里。」且不显示跳转按钮；「查看已取件/查看待取件」按钮切页签后保留人员筛选，并把焦点移到新激活页签 |
| 实测 | 390×844：人员条宽 358、滑块宽 117.98 / 高 40、按钮 118×40；`all` 滑块 x=18，`fu` x=136，`mei` x=254；筛选 小明 后待取卡片 p1/p3、已取 p5/p7/p9；切人、切页签、划切、详情标记、撤销后 `data-active` 保持 `fu/mei`；320/360/375/390/430/1280 无横向溢出 |

> 旧 `.filters` / `.chip` / `.chip-dot` 样式已删除，Space 移植时请用本节 `.people` / `.people-thumb` / `.person-btn` / `.person-dot` / `.person-count` 替换旧胶囊。

### 0.2 详情面板底部留白修复（待取 / 已取统一）

**问题复盘**：移植版截图在「更新时间 / 取件时间」信息组下方多出一大块空白（两页签都有）。典型原因是面板高度没有贴合内容：面板被设置了固定/最小高度，或 `.detail { flex: 1 }` 在固定高度父级中把详情区撑满（内容少也占满整块），或底部 padding 加在了外层容器上。

**原型处理（已落地）**：

1. CSS：`.detail` 默认改为 `flex: 0 0 auto`（只包围自身内容），`padding: calc(2 * var(--u)) calc(18 * var(--u)) calc(20 * var(--u)) calc(22 * var(--u))` —— 底部 padding 就是 **20 设计 px**（390 宽下 20.00px）。
2. 只有内容自然高度超过 `maxH = vh - 58 - 16`（横屏等矮视口）时，面板才加 `.is-scroll` 并固定为 `Hp = maxH`；`.panel.is-scroll .detail { flex: 1 1 auto; min-height: 0; overflow-y: auto; overscroll-behavior: contain; -webkit-overflow-scrolling: touch; }`。
3. 正常竖屏：`scrollable = naturalH > maxH + 0.5` 为 false 时，`morph.style.height = 'auto'`、`panel.style.height = 'auto'`（不写死高度），`Hp = naturalH`，面板高度 = hero + detail 的自然高度；**不再有可被 `flex:1` 撑出的空白**。
4. 测量顺序（`openDetail`）：
   - `resetOverlay()` 清掉上一次的高度、`.is-scroll`、inline 样式；
   - `overlay.hidden = false; overlay.style.visibility = 'hidden'`；`panel.innerHTML = detailHTML(p)`；
   - `panel.style.height = 'auto'; morph.style.height = 'auto'; clipPath = 'none'; transform = 'none'`；
   - 读取 `overlayRect` 与 `naturalH = panel.getBoundingClientRect().height`；
   - `maxH = max(240, vh - 58 - 16)`；`scrollable = naturalH > maxH + 0.5`；`Hp = scrollable ? maxH : naturalH`；
   - 仅 `scrollable` 时写 `morph.style.height = Hp + 'px'`、`panel.style.height = Hp + 'px'` 并加 `.is-scroll`；否则保持 `auto`；
   - 再计算 `finalX/finalY`、`s0`、`r0`、`h0`、`clipBottom`、`f0` 等转场几何（与首轮完全一致）。

**实测（390×844，无滚动）**：

| 面板 | 面板高度 `Hp` | `.detail` 高度 | 最后一个控件底边 → 面板底边 | `.detail` scrollHeight / clientHeight | `is-scroll` |
|---|---|---|---|---|---|
| 待取件（标记为已取件） | 409.58px | 258.63px | **20.00px** | 259 / 259 | false |
| 已取件（已取件状态行） | 407.58px | 256.63px | **20.00px** | 257 / 257 | false |
| 375×812 | 391.28px | 247.00px | 19.16px | 247 / 247 | false |
| 360×780 | 378.00px | 240.00px | 18.31px | 240 / 240 | false |
| 320×568 | 344.25px | 223.00px | 16.09px | 223 / 223 | false |
| 844×390 横屏 | 316.00px | 165.00px（可视） | 内部滚动 | 257 / 165 | true |

> 说明：底部 padding 随 `--u`（cqw）等比缩放，所以 375/360/320 下分别是 19.16 / 18.31 / 16.09px；需要所有宽度都严格 20px 时，把 `.detail` 的 padding-bottom 改为固定 `20px` 即可（不影响内容）。

**给 Muse 的对照清单（移植版仍有空白时逐项查）**：

- [ ] 面板 / `.detail` 是否残留固定高度、`min-height`、`height:100vh` 或 `flex:1`？非滚动状态必须是 `height:auto` + `.detail { flex: 0 0 auto }`。
- [ ] 测量 `naturalH` 时 `morph / clip / panel / detail` 是否都处于 `height:auto` 且未带上一次的 inline height？每次打开前必须 `resetOverlay()` 清空。
- [ ] 底部 padding 是否只在 `.detail` 上加了一次 `20 设计 px`？不要同时给 `.panel` / 内层最后一个按钮再加 padding 或 margin-bottom。
- [ ] 「更新时间」行下方本来就应有「复制取件码/复制单号」按钮行（高 46 设计 px + 上边距 14）+「标记为已取件 / 已取件状态行」（高 44–46 + 上边距 8），到面板底边再留 20px；三者合计约 132px。若空白明显大于这段操作区，就是面板高度未贴合内容，而不是底部 padding 过大。
- [ ] 只有 `is-scroll` 时 `.detail` 才能 `flex:1 1 auto; min-height:0; overflow-y:auto`；否则它会把多出来的空间变成空白。
- [ ] 操作按钮是否被隐藏/条件渲染后仍保留外层高度占位？本轮把详情内所有按钮均放在正常文档流（无绝对定位）。

### 0.3 自查顺手修掉的细节（转场/交互）

| 项 | 原状 | 本轮处理 | 验证 |
|---|---|---|---|
| 切换筛选/页签后立刻点卡片 | 旧 `.list-enter` 同时做 `translate3d(0,8px,0)→0` 与 opacity（260ms）；若在动画中点卡片，`getBoundingClientRect()` 会量到偏移中的矩形，浮层从偏移位置起飞，首帧与卡片错位 | `@keyframes listIn` 改为**仅 opacity 0→1**（220ms），卡片矩形从切换第一帧起就稳定；滑动感交给页签/人员滑块（280ms）、滑块底色（220ms）和 NumberFlow 滚数 | 筛选切到 小明→全部 后下一帧立即 `card.click()`：`tapRect = {left:16, top:250.578, w:358, h:165.72}`，t=0 hero `{left:16, top:250.578, w:358, h:165.77}`，完全对齐 |
| 空状态「查看已取件/查看待取件」按钮 | 点击后按钮被重绘，焦点落到 `body` | `switchTab(tab, { focus:true })`，焦点落到新激活的页签 | 键盘/VoiceOver 上下文不丢 |
| 顶部间距 | 人员条比旧胶囊高 8px，若保持原间距会把卡片往下挤 | header 下边距 18→16、页签下边距 12→10、列表头 padding-bottom 10→9、`people` 下边距 10 | 390×844 首卡 top=250.58（仅比原来 +/−1px 级别），3 张待取仍一屏放下（scrollHeight=844） |
| 撤销 Toast 点击后的焦点 | `hideToast()` 把动作按钮设为 hidden，点击后焦点掉到 `body` | 撤销回调执行后，若浮层关闭且焦点仍在 `body`，调用 `focusActiveTab()` | 键盘 Enter 或鼠标点击撤销后，焦点均为当前激活页签；筛选保持 |
| 关闭/收起、阴影、色条、刀光、礼炮、复制、手势阈值 | — | **未改动**，沿用首轮方案与参数 | 关闭末帧仍与列表逐像素一致（diff max 0） |


### 0.4 配色升级与驿站/丰巢平台色区分（历史·第二轮；已被 §0.6 蓝白体系替代）

**目标**：在暖灰底上提高克制的高级感；让「去菜鸟驿站」与「去丰巢柜」一眼可分，同时不与账号色、状态色打架；所有颜色对比度达标、不使用渐变。

| 语义 | 新值 | 用途 / 说明 |
|---|---|---|
| 背景 `--bg` | `#f2ede6` | 从 `#f3efe9` 去掉一点黄调，暖灰亚麻感，更稳；桌面端大面积留白也不显“奶油” |
| 表面 `--surface` | `#ffffff` | 卡片、面板 |
| 信息组底 | `#f7f3ee` | 详情里的地址/营业时间/更新时间分组 |
| 主文字 / 次要 / 三级 | `#1d1915` / `#655d55` / `#726960` | 对比度（对背景）15.0 / 5.55 / 4.62；对白 17.5 / 6.46 / 5.38 |
| 描边 / 填充 | `rgba(45,34,24,.08)` / `rgba(101,85,68,.07)` | 统一到暖中性墨棕，不再偏橙 |
| 强调 `--accent` | `#b4532f`；文字 `--accent-ink #964326`；tint `rgba(180,83,47,.10)` | 焦点、激活计数、空状态图标、标记按钮；文字对比度 5.8–6.1 |
| 账号 · 小明 | bar/dot `#be5f3a`；tint `#f8ece5`；头像/浅底文字 `#9a4325`；人员滑块 `#a84f2d` | 同一陶土色相四档；头像字对比度 5.66；滑块白字 5.50 |
| 账号 · 小满 | bar/dot `#2e7c6c`；tint `#e7f2ee`；头像/浅底文字 `#1f6155`；人员滑块 `#20695b` | 同一玉绿色相四档；头像字对比度 6.32；滑块白字 6.50 |
| 状态 · 待取 | 文字 `#8f5514` / 底 `#faefdd` | 琥珀棕；对比度 5.31（替代旧的偏橙黄） |
| 状态 · 已取 | 文字 `#4b6658` / 底 `#e9f0ec` | 鼠尾草绿；对比度 5.43 |
| 平台 · 菜鸟驿站 | `--brand-cainiao #2b4a88` on `--brand-cainiao-bg #e9eef9`；SVG 方底 `#31569f` + 白箭头 | 靛蓝；对比度 7.41；只出现在平台徽标与图标 |
| 平台 · 丰巢柜 | `--brand-fengchao #783e5e` on `--brand-fengchao-bg #f4e9f0`；SVG 方底 `#88496e` + 奶油横条 `#fff7f2` | 梅子紫；对比度 6.70；与蓝色菜鸟、陶土/玉绿账号色、琥珀待取、鼠尾草已取都不同色相 |
| 遮罩 / Toast | `rgba(26,20,15,.38)` / `rgba(29,25,21,.92)` | 统一暖墨色；scrim 模糊仍为 9px |
| 人员滑块 | 全部 `#1d1915`、小明 `#a84f2d`、小满 `#20695b` | 白字 17.47 / 5.50 / 6.50；激活计数胶囊 `rgba(0,0,0,.20)` 白字（≥6.9） |
| 提示条（登录过期） | 复用待取色：`#8f5514` on `#faefdd` + 0.5px 内描边 | 不新增第 6 种语义色 |

**平台色落地位置（回传对照）**：

- `BRANDS` 名称改为 `菜鸟驿站` / `丰巢柜`，卡片与面板 hero 右上角的品牌徽标直接显示这 4/3 个字（不再只是“菜鸟/丰巢”小字），一眼能看出取件地点类型；
- `.brand-cainiao / .brand-fengchao` 使用上表 CSS 变量；`ICON.cainiao / ICON.fengchao` 的内联 SVG 方底与图案色同步更新；
- 徽标仍是小胶囊，不更换主色条（主色条仍为账号色，符合「账号色条」的共享元素要求）；平台色不用于按钮、页签、滑块、阴影或装饰；
- 平台色只用「蓝 vs 梅子紫」这一对高区分、低饱和色，与账号色/状态色完全错开；文案仍以实际驿站名为准。

### 0.5 持久化 / 缓存 / 体验优化（对应补充 12:34）

> 原型在单文件里实现了 localStorage 版本；Space 可原样用这套 key/语义或换成 IndexedDB/React Query persist。**存什么、存多久、失效条件**见下表。**第四轮已将 key 升级为 `kd.cache.v3` / `kd.ui.v2`、内容加入 accounts，见 §0.9；TTL/软过期/登录过期/回滚策略沿用。**

#### 存储内容

| 存储 key | 内容 | 大小 / 说明 |
|---|---|---|
| `kd.cache.v2` | `{ schemaVersion: 2, savedAt, syncedAt, loginState, parcels }` | `parcels` 为清洗后的 `ParcelVM`（id/account/brand/station/address/hours/code/courier/tracking/status/updatedAt/pickedAt）；不含任何 cookie、token、手机号、真实取件码（原型为虚构 mock） |
| `kd.ui.v1` | `{ v: 1, tab, filter, scrollY, savedAt }` | 页签、人员筛选、滚动位置；切页签/筛选时重置到顶部并写入，滚动 140ms 防抖写入；打开浮层/关闭后也写回 |

**不存**：打开的面板 id、Toast、overlay 状态、礼炮/刀光、手动刷新冷却 `lastManualAt`（仅当前会话内存）、真实登录凭据。  
**缓存失效 / 校验**：`schemaVersion !== 2` 或 `v !== 1` 丢弃；`tab/filter` 不在枚举范围内丢弃；逐条校验 parcel（id 非空且不重复、account/brand/status 合法、updatedAt 有限数），坏条目跳过；清洗后为空则视为无效缓存，不覆盖 last-good。`localStorage` 不可用/配额满/隐私模式：`readStorage/writeStorage` 全部 try/catch 静默降级为内存态，页面仍可用，只是刷新后回到种子数据。

#### 启动与同步流程（stale-while-revalidate）

1. **同步读取缓存**（脚本末尾立即执行，在首帧渲染之前）：`kd.cache.v2` 有效则直接作为初始 `parcels` 与 `syncState.syncedAt/loginState`；并校验 `kd.ui.v1` 还原 `tab / filter`。
2. **首帧直接渲染缓存数据**：`renderAll({ animate:false })`（不播卡片淡入、不闪空、不跳版），`renderSyncBanner()` 按缓存的 `loginState` 决定是否显示过期提示条；若 `initialUI.scrollY > 0`，下一个 rAF `scrollTo(0, scrollY)`（history.scrollRestoration 设为 manual）；随后 `fxResize()`。
3. **约 0.5s 后静默 revalidate**：`runSync('auto')`；成功则更新 `syncedAt` 并回写缓存，**若远端快照与本地一致不重绘**（`replaceParcelsFromRemote` 先清洗 + JSON 比较）；有差异才 `renderAll({animate:false})`，不闪空。浮层打开期间（`state.phase !== 'closed'`）暂不替换列表，关闭后再合并，避免打断转场。
4. **可见性驱动**：`visibilitychange` 变为 visible 且距上次成功同步超过 `CACHE_SOFT_TTL = 10min`、且无浮层、非 `expired` 时触发静默同步；每 60s 的定时器只做同样的过期检查，隐藏页签不发请求。首屏的 500ms 同步不受 10 分钟限制（SWR 挂载即校验，但静默不阻塞）。
5. **手动刷新**：`#refreshBtn` 单飞（`inFlight` 时提示「正在同步…」）、30s 冷却（`SYNC_COOLDOWN_MS`，冷却内提示「刚刚已更新」不请求）、成功「已是最新」、网络失败「网络不太稳定，请稍后再试」并保留缓存，登录过期时提示「登录已过期，请重新扫码」且保留 last-good。
6. **登录态过期**：`syncState.loginState === 'expired'` 时，永久保留 `parcels` 不清空；在 header 下显示 `#syncBanner`（role=status）「当前为上次同步数据 · 登录已过期，请重新扫码」；缓存也写 `loginState:'expired'`，刷新后提示条仍在；`runSync` 拒绝 `AUTH_EXPIRED` 并保留数据；只有 `restoreLogin()`（真实流程为重新扫码成功）或下一次成功同步才清除。可见性自动同步与定时器在 expired 时不再骚扰请求。在途同步会记录启动时的 `loginEpoch`，期间登录态被外部标记过期/恢复（generation 改变）时丢弃该次结果，避免过期的成功响应覆盖提示条或把 expired 误写回 valid。
7. **乐观更新 + 失败回滚（标记已取件）**：`commitMark(id)` 先本地改 `picked`、`renderAll`、`saveCache`、弹「已移入已取件 / 撤销」；再调用 `mockRemoteMark(id, stamp)`（320ms 模拟远端；Space 替换为真实接口）。成功则结束；若失败且该包裹仍是同一 `stamp` 的 picked 状态，则回滚为 `pending`（恢复原 `pickedAt/updatedAt`）、重绘、写回缓存、Toast「标记失败，已恢复到待取件」（若 `AUTH_EXPIRED` 则「登录已过期，标记未保存」并显示过期条）。若用户已点「撤销」或再次操作（`pickedAt !== stamp`），迟到的失败不会覆盖新状态。撤销同样即时回滚 count/缓存并提示「已恢复到待取件」。
8. **调试模拟入口（生产删除）**：`__KD__.failNextMark()` 下一次标记远端失败；`simulateSyncFailure()` 下一次同步网络失败；`simulateLoginExpired()` / `restoreLogin()`；`syncNow('manual')`；`applyRemote(list)` 以远端列表触发 `replaceParcelsFromRemote`；`clearLocalCache()` 清两个 key。

#### 时长 / 失效条件表

| 项 | 时长 / 条件 | 说明 |
|---|---|---|
| 数据缓存保留 | 不过期清空；只在 schema 不匹配、`clearLocalCache`、重新登录清理或用户清除站点数据时丢弃 | 登录过期也保留（last-good） |
| `syncedAt` 软过期 | `10 min`（`CACHE_SOFT_TTL`） | 可见/定时检查时超过则后台静默 revalidate；显示缓存不受软过期影响 |
| 首屏后台同步 | 首帧渲染后约 `500ms` | 不阻塞首屏、不闪空；与缓存是否新鲜无关 |
| 手动刷新冷却 | `30 s`（`SYNC_COOLDOWN_MS`，仅内存、刷新重置） | 冷却内直接「刚刚已更新」 |
| 乐观写失败回滚 | 远端返回失败后（mock 320ms） | 仅当 `stamp` 未变；状态/缓存/计数一起回滚 |
| UI 状态 | `kd.ui.v1` 全会话保留；tab/filter 切换时 scrollY 归 0 并写入；滚动 140ms 防抖写入 | 模式下不存浮层；schema/枚举非法则回退 pending/all、滚动 0 |
| 后台定时检查 | 每 `60 s` 一次过期判断（隐藏页签跳过） | 只读时间戳，不频繁请求 |
| Toast / 礼炮等 | 不持久化 | Toast 3.6s；礼炮由库自动清理 |

> Space 移植提醒：若 `parcels` 含真实取件码，localStorage/IndexedDB 属于同源脚本可读的敏感缓存，务必按账号命名空间隔离、退出登录/切换账号时清空，禁止在其中存 cookie/token/手机号；SSR/首屏可先渲染缓存，缓存未命中再显示骨架屏（本原型首次无缓存时同步种子数据，不存在空窗）。

### 0.6 第四轮：蓝白配色与四类地点色（替换暖灰陶土）

**基准**：对齐 X 视频参考——浅灰蓝背景、纯白卡片、亮蓝主色（按钮/选中态）、浅蓝 tint、少量绿色成功色、深灰近黑文字、柔和冷调阴影、圆角卡片；无渐变、无金色/奶油纸色。上一轮暖灰陶土 token（`#f2ede6` / `#b4532f` 等）已全部替换，§0.4 仅作历史记录。

| 语义 | 最终取值 | 对比度 / 说明 |
|---|---|---|
| 背景 `--bg` / 表面 | `#f2f5f9` / `#ffffff`；信息组 `--surface-2 #f7f9fc` | 浅灰蓝底 + 纯白卡（贴合参考画面） |
| 主文字 / 次要 / 三级 | `#1d2129` / `#5b6575` / `#65707f` | 对背景 14.75 / 5.39 / 4.60:1；对白 15.7 / 5.89 / 5.03:1 |
| 描边 / 填充 | `rgba(29,33,41,.08)` / `.14`；`rgba(91,101,117,.07)` / `.12` | 冷灰描边，阴影统一 `rgba(15,23,42,…)` |
| 主色蓝 | `--accent #1677ff`；填充按钮/强文字 `--accent-strong #0b67ec`；文字 `--accent-ink #0b5fd6`；`--accent-tint rgba(22,119,255,.10)` | 白字在 `#0b67ec` 上 5.04:1（满足 4.5）；`#1677ff` 仅用于焦点圈/图标/tint，不承载小号白字；对背景 4.28:1（非文本 3:1 达标） |
| 状态 · 待取 | `#0f5cd1` on `#e8f2ff` | 亮蓝 tint + 深蓝文字；5.35:1（与参考的选中/标签蓝一致） |
| 状态 · 已取 / 成功 | `#0f7b3f` on `#e7f6ed`；`--success #12a150` | 少量绿色只用于成功/已取；4.79:1 |
| 警示条（登录过期） | `#9a5b00` on `#fff4e6`，内描边 `rgba(154,91,0,.18)` | 5.0:1；仅此一处暖色，不与地点/账号色混用 |
| 遮罩 / Toast | `rgba(15,23,42,.38)` + blur 9px；Toast `rgba(20,26,36,.92)` | 冷调墨色 scrim / 深色胶囊 Toast |

**四类地点标识（卡片与详情 hero 右上角胶囊 + 图标，一眼分清去哪取）**：

| 地点 | 文案 | 文字 / 底色 | 内联 SVG 图标 | 设计意图 |
|---|---|---|---|---|
| 菜鸟驿站 | `菜鸟驿站` | `#0f67e8` on `#e8f2ff` | `#0f67e8` 方底 + 白色纸飞机/驿标 | 天蓝，延续菜鸟蓝认知；对比度 4.50:1 |
| 丰巢柜 | `丰巢柜` | `#b45309` on `#fff2e0` | `#d97706` 方底 + 奶油白双横柜格 | 暖橙琥珀，与蓝色/紫色/青色及状态绿错开；4.55:1 |
| 门卫室 | `门卫室` | `#5b3fd6` on `#efeaff` | `#6236c9` 方底 + 白盾牌 | 紫罗兰，区别于快递品牌蓝与账号色；5.72:1 |
| 家门口 | `家门口` | `#0b7a6b` on `#e3f5f1` | `#0b7a6b` 方底 + 白小屋 | 青绿，与状态绿（偏黄绿）和丰巣橙区分；4.64:1 |

- 四套 class：`.loc-cainiao / .loc-fengchao / .loc-guard / .loc-door`（旧 `.brand-cainiao/.brand-fengchao` 已删除）；数据模型由 `brand` 升级为 `location`，取值 `cainiao | fengchao | guard | door`，`LOCATIONS` 统一维护名称/图标/徽标色。卡片和详情共用 `heroHTML()`，所以详情徽标与卡片完全一致，共享元素转场不受影响。
- 详情信息行第一项由「驿站地址」改为「取件地点」，兼容驿站/快递柜/门卫室/家门口四类。
- 平台/地点色只用于地点徽标与图标，**不用于**主按钮、页签、账号点/色条、状态胶囊、阴影或装饰；账号色条仍由账号决定（共享元素要求），所以同一卡片上「左账号色条 + 右地点徽标」可同时区分人与地点。

**账号色板（动态人员按 `colorIndex` 轮转，6 色）**：

| # | 色系 | color（bar/dot） | tint | ink（浅底文字） | thumb（深底白字） | 白字对比度 |
|---|---|---|---|---|---|---|
| 0 | 玫红（默认小明） | `#c2255c` | `#fdebf1` | `#9f1a48` | `#b21f52` | 5.66 |
| 1 | 靛蓝（默认小满） | `#3b5bdb` | `#edf0ff` | `#2f49b8` | `#3550c8` | 5.67 |
| 2 | 青蓝（默认阿树） | `#0b7285` | `#e3f4f7` | `#075b6b` | `#0a6576` | 5.59 |
| 3 | 石墨 | `#5c5f66` | `#eef0f3` | `#3f4349` | `#4a4e55` | 6.40 |
| 4 | 莓紫 | `#9c36b5` | `#f9e9fc` | `#7c2a91` | `#882f9f` | 5.82 |
| 5 | 橄榄 | `#5c7a1e` | `#f2f7e6` | `#466015` | `#506b19` | 4.93 |

- 账号色用于左色条、头像底/字、下拉菜单/触发器的账号点；主色蓝只用于交互与选中，状态待取蓝、已取绿；地点徽标用上表四色。冷色主调干净统一，少量暖色（丰巢橙、警示琥珀）克制。
- **绝不再出现写死的“小满/某某”**：`accounts` 是运行期数组；初始 mock 仅「小明」为真实账号（`demo:false`），「小满」「阿树」为演示人员（`demo:true`）；老版本出现的“小满”已从账号数据/筛选器中移除（历史文档中的举例已替换为演示名小满）。

### 0.7 第四轮：人员筛选改为 Floating UI 下拉（动态人员）

**DOM（`#peopleFilter`）**：

```html
<div class="people-filter" id="peopleFilter">
  <button class="people-trigger" id="peopleTrigger" aria-haspopup="listbox" aria-expanded="false"
          aria-controls="peopleListbox" aria-label="按人员筛选">
    <span class="trigger-avatar is-all" id="peopleTriggerAvatar"></span>
    <span class="trigger-label" id="peopleTriggerLabel">全部人员</span>
    <span class="trigger-count"><number-flow id="peopleTriggerCount"></number-flow></span>
    <svg class="trigger-chevron">…</svg>
  </button>
  <div class="people-popover" id="peoplePopover" hidden>
    <div class="people-menu" id="peopleListbox" role="listbox" aria-label="选择人员"></div>
    <div class="menu-divider"></div>
    <div class="menu-manage" role="group" aria-label="演示人员管理">
      <span class="menu-manage-label">演示</span>
      <button class="manage-btn" id="addDemoBtn" type="button" data-account-action="add">＋ 添加人员</button>
      <button class="manage-btn" id="removeDemoBtn" type="button" data-account-action="remove">－ 移除末位</button>
    </div>
  </div>
</div>
```

**触发器**：长 358px（全宽）、高 44px、圆角 14px、白底 + 0.5px 描边；左 24px 头像（全部时浅蓝底 people 图标；选中人员时显示该账号色 tint 底 + 首字）、当前人员名、右侧浅蓝计数胶囊（NumberFlow 滚数）、16px 箭头；展开时蓝色 1.5px 内描边 + 150ms、箭头旋转 180°（220ms）。`aria-label` 同步为「人员筛选：小满，待取 1 件，展开菜单」。
**菜单**：由 `renderPeopleMenu()` 从 `accounts` 实时生成——第一项固定「全部人员」（蓝色 people 图标），其后每个账号一项：8–9px 账号色点（3px tint 外圈）+ 名字 + 右对齐计数胶囊；选项高 44px、圆角 11px；选中项浅蓝 tint `#e8f2ff` 背景 + 蓝色文字/计数；每项带「{name}，{待取|已取} N 件」`aria-label` 与 `role=option aria-selected`。菜单内计数与页签联动：待取页签=各自待取件数、已取页签=各自已取件数（不区分地点，菜鸟/丰巢/门卫室/家门口合并计数）。
**演示人员动态增删**（原型限定，Space 生产环境替换为账号管理/后端人员列表）：
- 初始 accounts：`u1 小明`（`demo:false`，不可移除）、`u2 小满`、`u3 阿树`（后二者 `demo:true`）。**不再有写死的小红/固定双人**；Space 只要把 `accounts` 换成真实人员数组（id/name/colorIndex），下拉与计数自动更新。
- `＋ 添加人员`：从 `DEMO_NAMES = ['小满','阿树','林乔','知夏','一禾','南乔']` 取未使用的名字 → 新 `u{n}`、取未占用的 `colorIndex`、`demo:true`；同时生成 1 件待取 + 1 件已取虚构包裹（地点轮流覆盖 门卫室/家门口/丰巢柜/菜鸟驿站，取件码字段也会在 `stationOrderPickUpCode / pickupCode / packageStation.authCode` 之间轮换）并 `renderAll({animate:false})`、`saveCache()`；菜单保持打开并即时刷新选项、更新 Floating UI 位置，焦点留在添加按钮；最多 12 人或名额用尽后禁用按钮。
- `－ 移除末位`：从后往前找最后一个 `demo:true` 的账号，移除该账号及其全部包裹；若当前筛选正是该人员则回退 `filter='all'`；`saveCache()`、重绘、菜单即时刷新并把焦点交给可用的管理按钮；无演示人员时按钮禁用；最终只剩小明仍可用。实测：移除林乔、阿树、小满后菜单仅「全部人员 2 / 小明 2」（待取），已取 1；刷新后仍保持；重新添加得到新 `u5` 小满，颜色/包裹/计数恢复。不存在任何写死的「小明/小满/小红」筛选分支；筛选键即 `account.key`。
**定位完全委托 Floating UI**（`@floating-ui/dom 1.8.1`，MIT；bundled core 1.8.1 + utils 0.2.13；IIFE 21.6KB min / 8.6KB gzip，已内联并保留 MIT 许可证）：
```js
lib.computePosition(trigger, pop, {
  placement: 'bottom-start', strategy: 'fixed',
  middleware: [
    lib.offset(6),
    lib.flip({ padding: 12 }),
    lib.shift({ padding: 12 }),
    lib.size({ padding: 12, apply({ availableWidth, availableHeight, rects }) {
      pop.style.minWidth = `${Math.max(rects.reference.width, 220)}px`;
      pop.style.maxWidth = `${Math.max(220, Math.min(availableWidth, 430))}px`;
      pop.style.maxHeight = `${Math.max(120, availableHeight)}px`;
      listbox.style.maxHeight = `${Math.max(88, Math.min(340, availableHeight - 76))}px`;
    } })
  ]
}).then(({x, y}) => { pop.style.left = `${Math.round(x)}px`; pop.style.top = `${Math.round(y)}px`; });
stopAutoUpdate = lib.autoUpdate(trigger, pop, updatePeopleMenuPosition,
  { ancestorScroll: true, ancestorResize: true, elementResize: true, animationFrame: false });
```
- 打开前先按 trigger 矩形做一次性预置（避免首帧出现在 0,0），随后立即由 `computePosition` 精确定位；滚动/缩放/内容尺寸变化由 `autoUpdate` 跟随；关闭时调用 `stopAutoUpdate()` 清理。
- 实测：390 宽触发器 `[16, 172.58, 358×44]`，菜单 `[16, 223, 358×250.5]` 紧贴下方 6px；320 宽菜单 `[13, 213, 294×250.5]`，375/1280 同样对齐；844×390 横屏时 `size` 把菜单限制为高 155.4、列表内部滚动，`flip+shift` 保持在视口内（`bottom 378.4 < 390`）；全部 `scrollWidth == innerWidth`。若库加载失败保留 trigger 下方兜底定位（正常路径始终走 Floating UI）。
- 菜单开合动画 `menuIn 170ms var(--ease)`：仅 `opacity + translate3d(0,-5px,0)→0 + scale(.98→1)`；`prefers-reduced-motion` 下全局 0.01ms 关闭。
**交互/键盘/关闭**：点击触发器切换；触发器 `ArrowDown/ArrowUp` 打开并聚焦选中项/末项；菜单内 `ArrowDown/ArrowUp/Home/End` 在选项间移动（滚动到可见）、`Enter/Space` 通过原生 button click 选择、`Escape` 关闭并把焦点还给触发器；Tab/Shift+Tab 离开浮层由 `focusout` 自动关闭；`document pointerdown` 捕获阶段在点击浮层/触发器之外时关闭；选择项后关闭、应用筛选、列表淡入（220ms）、滚动回顶并 `saveUi()`；管理按钮不关闭菜单；`peopleMenuOpen` 时打开详情/切换页签会自动关闭菜单。`aria-expanded`、`role=option/aria-selected` 实时同步。
**账号增删与筛选状态**：`state.filter ∈ {'all'} ∪ accounts.key`；账号被移除时 `ensureFilterValid()` 回退 `'all'`；`kd.ui.v2` 仅在 filter 仍存在于 accounts 时恢复；切页签、划切/详情标记、撤销、空状态跳转均保持当前人员筛选；筛选后 `filteredItems()` 按 `p.account === filter` 过滤，全部地点合并。

### 0.8 第四轮：取件码「消失」回归修复规格（重点）

**现象/根因**：移植版界面出现「取件码未下发，去菜鸟 App 查看」，但同一包裹此前有码。最常见根因是移植/清洗把 `packageStation.authCode` 的保留写成了 `showAuthCode === true` 严格布尔门禁，而真实返回里 `showAuthCode` 可能是字符串 `"true"`、数字 `1`、缺失或与 `authCode` 不同步；或者清洗逻辑只认 `pickupCode` 一个字段；或者同步返回 0 件时用空列表覆盖了 last-good。以上全部不允许。

**必须遵守的提取规则（原型 `extractPickupCode(raw)` 已实现并测试）**：

1. 依次检查并取第一个非空字符串（trim 后）：
   `raw.stationOrderPickUpCode` → `raw.stationOrderPickupCode` → `raw.pickUpCode` → `raw.pickupCode` → `raw.packageStation.authCode` → `raw.packageStation.stationOrderPickUpCode` → `raw.packageStation.pickUpCode` → `raw.packageStation.pickupCode`；
   若上游/缓存已有非空 `code`，优先保留它（`raw.code || extractPickupCode(raw)`）。
2. **`showAuthCode` 绝不能作为过滤条件**：无论它是 `true`、`"true"`、`1`、缺失、`false` 或其他类型，只要 `authCode` 有非空值就必须显示/保留；`showAuthCode` 只能作为诊断信息，不能 gate 已有取件码。
3. 任一字段有值就显示并允许复制；**只有全部字段为空/空白**才视为「平台未下发」，显示小号正文「取件码未下发」（`.code-empty`，18px 常规色），复制时 Toast「取件码未下发，可到菜鸟 App 查看」，不伪造取件码。
4. 已签收取件码：产品口径为「任一有值必须显示」，历史 `authCode`/`pickUpCode` 有值同样展示（不得因旧 README 的「已签收不写 pickupCode」规则清空已存在的展示码；若确需隐藏只在展示层另行产品决策，不得在数据清洗里丢字段）。
5. 同步/对账（`replaceParcelsFromRemote(next)`）：若远端数组为空、全部非法、或清洗后 0 条，**返回 false，不覆盖现有 parcels/accounts/取件码**；保留 last-good 缓存。Space 同步接口返回 0 件时必须按「拒绝覆盖 + 保留缓存 + 提示上次同步/核验」处理（除非明确为后端权威清空事件并有独立标记）。
6. 缓存清洗 `sanitizeCachedParcels(list, accounts)`：逐条校验 id/account/location/status/updatedAt/tracking，校验失败才丢条目；`code` 绝不作为有效性门槛；缓存里 `raw.code` 为空但对象仍带 `packageStation.authCode` 等字段时再次调用 `extractPickupCode(raw)`；空缓存/空 parcels 不覆盖 last-good。
7. 诊断日志只记「字段存在性/类型/是否非空」，**不打印取件码值**；Space 落库归一化时使用同样优先级并加上单测（下表）。

**原型实现位置**：`extractPickupCode()`、`normalizeRawParcel()`、`sanitizeCachedParcels()`、`replaceParcelsFromRemote()`（空列表 return false）、`.code-empty` 样式、面板复制 handler 的「取件码未下发，可到菜鸟 App 查看」Toast。

**自动化验证（Chromium 151）**：

| 用例 | 输入（虚构值） | 结果 |
|---|---|---|
| `authCode` + `showAuthCode: "true"`（字符串） | 待取 p2 丰巢柜 | 显示 `A3-0712`，详情可复制 |
| `authCode` + `showAuthCode: 1`（数字） | 待取 p4 家门口 | 显示 `5-201` |
| `authCode` 但 `showAuthCode` 缺失 | 已取 p6 丰巢柜 | 仍显示 `B1-0421`（未被清洗掉） |
| `stationOrderPickUpCode` | 待取 p3 门卫室 | 显示 `门-03-12` |
| `pickUpCode` / `pickupCode` | p5 / p7 / p8 | 均正常大字显示并可复制 |
| `authCode` + `showAuthCode:false` | 调试提取 + 远端刷新 p4 | `extractPickupCode` 仍返回该码；`applyRemote` 后 p4 显示 `K-9-88` |
| 所有码字段皆空 | 远端刷新 p3（仅 `showAuthCode:true`） | 卡片/详情显示「取件码未下发」，复制 Toast 正确；**不伪造** |
| 远端返回 `[]` | `applyRemote([])` | 返回 `false`，4 张卡片与 p1 取件码保持不变 |
| 缓存保存后刷新 | 已标记/localStorage v3 | `code` 字段随 parcels 持久化，刷新后正常显示 |

**给 Space 的落地清单（逐项对照）**：
- [ ] 在入口 `normalizeParcels` 用上述候选顺序提取取件码；`showAuthCode` 仅写入诊断字段，不参与 code 空值判断。
- [ ] 后端/同步若一次返回 `[]` 或全部记录被清洗掉：拒绝覆盖现有 `parcels.json`/缓存并标记 `EMPTY_REMOTE_SUSPECT`，保留 last-good；Space 显示「上次同步于 …」而非清空列表。
- [ ] 缓存读取/写入保留 `code`，不因 schema 迁移丢字段；若只存原始字段，则在渲染前统一 `extractPickupCode`。
- [ ] 仅在提取结果为空时展示「取件码未下发」文案；有码绝不显示该文案；复制按钮遵循同一判断。
- [ ] 为 4 类变体（字符串 true / 数字 1 / 缺失 / false）和四种字段名编写单测/集成测试（可直接照抄上表）。

### 0.9 第四轮：缓存 schema v3 与动态账号

- `kd.cache.v3`（`schemaVersion: 3`）：`{ schemaVersion, savedAt, syncedAt, loginState, accounts, parcels }`；`accounts` 保存 `key/name/initial/colorIndex/demo`；`parcels` 保存归一化后的 VM（`location` 四值、`code` 等）。启动先校验 accounts（去重、≤20、colorIndex 合法），再校验 parcels（account 必须存在、location 在四类内、code 从 `raw.code`/`extractPickupCode` 提取），任何 accounts/parcels 清洗为空都视为无效缓存并回到种子，不用空结果覆盖 last-good。
- `kd.ui.v2`（`v: 2`）：`{ v, tab, filter, scrollY, savedAt }`；`filter` 校验为 `'all'` 或仍存在于当前 accounts 的 key，否则回退 `'all'`；旧 `kd.cache.v2` / `kd.ui.v1` 被忽略（不读取）。演示账号增删/选择后 `saveCache()/saveUi()`；刷新后账号列表、人员筛选、页签、滚动仍还原。
- 原有 SWR/软过期 10 分钟/首屏 500ms 静默同步/手动刷新 30s 单飞/`loginEpoch`/登录过期保留 last-good 与提示条/乐观标记失败回滚逻辑全部保留；`applyRemote` 现在按 accounts 校验并保留取件码。测试：`applyRemote([])` 不清空；p4 远端 authCode `K-9-88` 在 `showAuthCode:false` 下仍提取；过期刷新后 banner 与 4 张卡片保留；失败标记回滚后 trigger 计数从 3 回到 4、选项计数同步。完整缓存策略见 §0.5（TTL/失效条件不变，仅 schema/内容升级以本节为准）。

### 0.10 第四轮：开源组件选型更新（优先复用）

| 组件 | 版本 / 许可 | 打包体积（min / gzip） | 本轮用途 / 选型理由 |
|---|---|---|---|
| **Floating UI DOM**（+ core / utils） | 1.8.1 / MIT | 21.6 KB / 8.6 KB | 新增。人员下拉采用 `@floating-ui/dom` 的 `computePosition`（fixed）+ `offset/flip/shift/size` + `autoUpdate`，翻转/边界避让/自适应最大高度/滚动跟随全由成熟库负责，**不手写定位**；体积小、零依赖框架、与 vanilla 单文件契合。`aria`/键盘仍由本页按 listbox 模式补齐（Floating UI 只负责定位）。 |
| **NumberFlow** | 0.6.2 / MIT（含 esm-env MIT） | 15.8 KB / 5.2 KB | 沿用：页签计数 + 人员下拉触发器计数滚动；组件原生自定义元素。 |
| **canvas-confetti** | 1.9.4 / ISC | 24.9 KB / 6.9 KB | 沿用：划切/详情标记礼炮彩带；独立 Canvas。 |
| 自研：转场 / 手势 / 刀光 / Toast / 下拉键盘交互 | — | 应用 JS | 仍限于无框架、与「单元素持久化 FLIP + 手势仲裁」强耦合的部分；Toast 在 Space React 建议用 Sonner，下拉在 Space 建议用 Floating UI React + Radix/Base UI，数字用 NumberFlow React；原 `USER-NOTE.md` 的 cmdk/Input OTP/Embla/dnd-kit/DayPicker/React Dropzone/TanStack Table 与本页功能无关或为 React 专用，未强塞进 vanilla 原型。 |

> 最终单文件 `index.html` 约 218 KB（gzip 约 61 KB；含第五轮顶部紧凑改造、第六轮手势/自动庆祝引擎与第七轮切卡渲染修复），其中 vendored 三组库（含许可证）约 66 KB（gzip 约 21–24 KB，随许可证文本压缩浮动）；`vendor` 不发起任何外部请求。全部开源许可原文随内联脚本保留。

> 第四轮端到端验证：390/375/360/320/1280/844×390 无横向溢出；4 张待取卡覆盖菜鸟驿站/丰巢柜/门卫室/家门口四徽标、账号色条区分三人；下拉位置由 Floating UI 精确定位并在 844×390 自动限高可滚；动态增删人员（林乔/阿树/小满 → 仅小明 → 再添加小满 u5）菜单/计数/缓存/滤镜（若删除当前人员回退全部）全部即时更新；刷新后 tab/filter 与新增账号保留；划切后筛选保持；取件码六种变体与空值/空远端用例通过；`t0` 主元素仍与卡片对齐（358×165.77 vs 165.72）、详情底部 gap=20.00px；无 console/pageerror。

### 0.11 第五轮：顶部小圆钮人员筛选 + 加号添加流程（删除全宽横栏）

**用户反馈**：全宽下拉横栏太丑；改为顶部那一栏的小圆钮（人员图标）+ 一个加号按钮，更简洁。**已落地：页签下方不再有任何筛选横栏，页签后直接是列表头 + 卡片。**

#### 顶部一栏布局

```html
<header class="top">
  <div class="top-copy">…日期 / 快递 / 摘要…</div>
  <div class="top-actions" id="topActions" role="group" aria-label="快捷操作">
    <div class="people-filter" id="peopleFilter">
      <button class="people-trigger" id="peopleTrigger" aria-haspopup="listbox" aria-expanded="false"
              aria-controls="peopleListbox" aria-label="按人员筛选">
        <span class="people-trigger-icon" id="peopleTriggerIcon"><!-- 默认 people 图标；选中某人时为首字 --></span>
        <span class="people-trigger-badge" id="peopleTriggerBadge" hidden></span>
      </button>
      <div class="people-popover" id="peoplePopover" hidden>…人员菜单（内容不变）+ 移除末位演示…</div>
    </div>
    <div class="add-filter" id="addFilter">
      <button class="icon-btn" id="addPersonBtn" type="button" aria-haspopup="dialog" aria-expanded="false"
              aria-controls="addPopover" aria-label="添加人员">＋icon</button>
      <div class="add-popover" id="addPopover" role="dialog" aria-labelledby="addTitle" tabindex="-1" hidden>…添加流程…</div>
    </div>
    <button class="icon-btn" id="refreshBtn" aria-label="刷新快递信息">刷新 icon</button>
  </div>
</header>
```

- `.top`：左 `.top-copy`（日期 / 大标题「快递」/ 摘要）`flex:1 min-width:0`；右 `.top-actions` 三个 40×40 圆形按钮，`gap:6px`，整体 `align-items:center`；按钮实际视觉 40px，`::after { inset:-2px }` 提供 44px 触控热区（视觉更轻巧）。
- 三个按钮同一蓝白体系：默认浅蓝 tint 圆底 `rgba(22,119,255,.10)` + 蓝色图标（`--accent-strong #0b67ec`）；`:active scale(.94)`；展开态外圈 `0 0 0 2px surface, 0 0 0 3.5px accent`。顺序：**人员筛选 · 加号添加 · 刷新**（即同步按钮左侧两个圆钮）。
- 390 实测：按钮 x=240 / 286 / 332，y=42.28，40×40；标题 x=18、摘要单行；页签 `y=118.58`，列表头 `y=172.58`，首卡 `y=196.58`（比有横栏时上移约 54px，首屏多露内容）；无横向溢出。360/375/320/844×390/1280 均不溢出（320 摘要自然折两行，标题/按钮不重叠）。
- 旧全宽触发器、`.trigger-label/.trigger-count/.trigger-chevron/.trigger-avatar` 及页签下的 DOM 区块全部删除；CSS 中不留死规则。

#### 人员筛选小圆钮状态

| 状态 | 视觉 | 说明 |
|---|---|---|
| 全部（默认） | 浅蓝 tint 圆底 + 蓝色 people 图标（与 USER-NOTE 中点名的 people 图标一致）；无角标 | `aria-label="人员筛选：全部人员，待取 N 件，展开菜单"` |
| 选中某人（如小满） | 圆底换为该账号 `--acct-tint` + 1.5px 账号色 `--acct` 内环 + 首字 `满`（`--acct-ink`，14px/750）；右下角账号色小角标显示当前页签该人件数（白字 10px/700，`box-shadow 0 0 0 2px var(--bg)` 与圆钮留缝） | 一眼看出筛的是谁 + 有多少件；`aria-label="人员筛选：小满，待取 1 件，展开菜单"`；切到已取页签角标随计数变 2，划切/撤销/失败回滚同步变化；`has-filter` 类移除后恢复 people 图标与无角标 |
| 展开态 | 蓝/账号色外圈（`aria-expanded=true`） | 与加号/刷新共用触控与按压反馈 |

- 小圆钮 40×40 CSS 像素，热区 44px；`peopleTriggerIcon` 与角标均 `pointer-events:none`，不会挡住点击；`peopleTriggerBadge[hidden]{display:none}`。角标纯文本即可（不重建 NumberFlow 自定义元素，避免小圆钮内布局跳动）；菜单/页签计数仍用 NumberFlow。
- 弹出菜单内容不变：`全部人员` + 每条实际 `accounts`（账号色点/首字不写死、名字、当前页签计数），`role=listbox/option`、`aria-selected`、键盘 ↑↓/Home/End/Enter/Space/Esc、Tab/focusout、点外关闭全部沿用；演示移除操作保留在菜单底部（单个按钮「－ 移除末位演示」，`data-account-action="remove"`），添加操作移到顶部加号。
- **Floating UI 定位更新**：触发器从 358px 宽条变为 40px 小圆钮，菜单宽高改为紧凑固定宽度 `width: min(272px, calc(100vw - 24px))`（不再拉满到 trigger 宽度）；`placement: 'bottom-end'`、`offset(8)`、`flip({padding:12})`、`shift({padding:12})`、`size({padding:12})`，`autoUpdate` 不变。实测 390：菜单 `[12, 90, 272×250.5]`（右缘由 shift 约束到视口内 12px，下方 8px 间距）；320：`[12, 91, 272×250.5]`；844×390：`[235, 90, 272×250.5]`；1280 桌面 `[446, 90, 272×250.5]`——全部在视口内、紧邻小圆钮。`openPeopleMenu()` 用 trigger 矩形做首帧预置（right - 272，clamp 12px），再由 Floating UI 精确定位；关闭时 `stopAutoUpdate()`。
- 小圆钮打开菜单时若加号弹层开着，会先 `closeAddPopover()`；反之打开加号弹层先 `closePeopleMenu()`。

#### 加号按钮与添加流程

- 顶部第二枚圆钮 `#addPersonBtn`（`＋` 图标，`aria-haspopup="dialog" aria-controls="addPopover"`）；点击/Enter/Space/ArrowDown 打开 `#addPopover`（非模态小卡片，`role=dialog`，`width: min(300px, calc(100vw - 24px))`，圆角 16、白底、冷调 shadow、`menuIn 170ms` 动效，由 Floating UI 以 `placement:'bottom-end'`, `offset(8)`, `flip/shift` 锚定在加号按钮右下方；同样使用 `autoUpdate` 并在关闭时清理）。
- 弹层内容：标题「添加人员」+ 小标「演示环境 · 注册后自动同步」；正文 `将添加虚构演示人员「林乔」并生成示例包裹。Space 生产环境此处接入扫码登录、导入 Cookie 或丰巢。`；主按钮 `添加演示人员 林乔`。名字随 `nextDemoName()` 动态变化（不在 JS 写死下一人）；无名可取或账号≥12 时按钮禁用并显示「演示人员已达上限」与对应说明。
- 确认：`addDemoAccount()` → 新 `u{n}`、取未占用 `colorIndex`、生成 1 待取 + 1 已取虚构包裹（地点轮换四类）→ `renderAll({animate:false})`、`saveCache()/saveUi()`；随后关闭弹层、Toast「已添加演示人员 林乔」、焦点回到加号按钮。人员菜单下一次打开即包含新人员；若当前筛选/页签保持，计数同步。实测添加后 `accounts=[小明,小满,阿树,林乔]`，菜单 `全部人员5/小明2/小满1/阿树1/林乔1`（待取），刷新后保留。
- 键盘/关闭：加号按钮 Enter/Space/ArrowDown 打开并聚焦主按钮；Escape 关闭并把焦点还给加号；Tab 离开 `#addFilter`（focusout）自动关闭；`document pointerdown` 捕获阶段点外关闭；打开详情/切页签也自动关闭；`aria-expanded` 同步。实测键盘 Enter 打开→Enter 确认→Toast/焦点回加号；Escape/点外关闭通过。
- 移除演示人员仍在人员菜单底部：只剩「－ 移除末位演示」按钮；全部演示人员被移除后按钮禁用、焦点落到当前选中选项（或触发器），筛选若指向被删人员自动回退「全部人员」，小圆钮恢复 people 图标、无角标；再加人后按钮恢复可用。Space 生产环境：加号按钮对应真实「添加账号」入口（扫码登录 / 导入 Cookie / 丰巢），演示文案与演示管理按钮应替换/隐藏；人员菜单只保留真实人员与「全部人员」。

#### 本轮回归

- 390/375/360/320/844×390/1280：顶部三圆钮不换行、不溢出、点击热区 40 视觉/44 命中，菜单与加号弹层全部在视口内；页签下无横栏，首卡直接跟在列表头后（390 首卡 y=196.58，比上轮上移）。
- 键盘：人员小圆钮 Enter 开菜单→↓ 选人→Enter 选中（焦点回小圆钮，菜单关闭）；加号键盘流程、Esc/点外关闭、移除至仅小明的焦点回退全部通过。
- 选中态：小满筛选后小圆钮显示首字「满」+ 靛蓝环 + 初始角标「1」，切已取页签角标变「2」，摘要/页签/列表头/列表一致；刷新后 `tab=picked/filter=u2`、首字/角标/列表恢复；移除该人员回退全部并恢复 people 图标。
- 其余成果保持：详情底部 gap 仍为 20.00px；t0 主元素仍与卡片对齐（`[16, 196.578, 358, 165.771]` vs 卡片 `165.72`，因头部更紧凑 y 上移）；蓝白配色、地点四色、取件码规格、转场、缓存、划切/礼炮均未改动且通过冒烟。
- 体积：最终 `index.html` 约 197 KB（gzip 约 55 KB），vendored 三组库及许可证未变。无 console/pageerror。

### 0.12 Toast 避让 Muse 底部 dock 栏（历史·已撤销：侧栏打开无 dock，见 §0.13）

**反馈**：点复制时的底部提醒与 Muse app 的底部 dock 栏重合/被挡住。**已落地**：`.toast { bottom: calc(var(--safe-bottom) + 92px); }`（原为 `+22px`，整体上移 70px；`z-index:80` 不变）。

- 统一作用于所有 Toast：复制取件码/单号成功或失败、已移入已取件 + 撤销、标记失败回滚、登录过期提示、刷新/同步提示、移除演示人员等——都走同一个 `#toast`，不需要逐个改。
- 92px = 预估 Muse dock 约 70px 占用 + 22px 呼吸间距 + 系统 `env(safe-area-inset-bottom)`；若 Space 实际 dock 高度不同，调这一个 CSS 变量/数值即可（建议范围 `safe-bottom + 88px~100px`）。不使用顶部 Toast，避免与状态栏/登录过期条冲突；横屏也可用（`bottom` 固定抬升，不会遮住 dock）。
- 实测 390×844：Toast 变为底边距视口 92px（之前 22px），复制取件码时 Toast 位置在 dock 之上，中心水平居中；其余布局/交互不变。保留 `role=status aria-live=polite`、3.6s 自动消失与「撤销」动作。

### 0.13 第六轮：Toast 复位 / 高灵敏手势 / 手指进程切卡 / 同步自动庆祝

#### 0.13.1 Toast 恢复默认位置（撤销 §0.12）

- 用户反馈：从侧栏打开页面没有 Muse 底部 dock 栏，之前为避让 dock 上移的改动不再需要。
- `.toast { bottom: calc(var(--safe-bottom) + 22px); }` 已从 `+92px` 恢复为 `+22px`；`z-index:80`、3.6s、`role=status aria-live=polite` 与所有复制/标记/撤销/同步提示共用不变。实测 390 复制提示底边距视口 22px。§0.12 仅作历史记录。

#### 0.13.2 手势仲裁：新阈值与实现（解决误判下滑、提高灵敏度）

| 项 | 新规则 | 说明 / 取舍 |
|---|---|---|
| 事件通道 | 触屏/鼠标/触控笔**统一走 Pointer Events** 跟踪（`pointerdown/move/up/cancel`）；`touchmove` 非 passive 只负责「认领后 preventDefault 阻止滚动」 | 实测 Chrome 触屏小幅移动（<15px）可能不派发 `touchmove`，之前只监听 touchmove 导致斜向 12px 不认领、松手被当点按打开详情；统一 Pointer 后识别稳定。 |
| 触屏横向 / 斜向 | `|dx| >= |dy| * 0.6` 且 `|dx| >= 10px` → 立即认领（任意速度） | 比旧 0.82/12px 更宽：约 ≤59° 的斜划都按横斜处理；轻快斜划 10px 即可进入切卡态。 |
| 触屏纵向 / 近纵向 | `dist >= 14px`、自**首次移动**起 `<= 200ms`、窗口平均速度 `>= 0.5 px/ms` → 认领 | 先按住再快速下甩不会被长按时间拖累（从移动开始计时）；慢速滚动通常 0.15–0.35 px/ms，不认领并交还浏览器；旧值 20px/220ms/0.8 太苛刻导致误判下滑。 |
| 鼠标 / 触控笔 | 任意方向 `dist >= 8px` 认领（原 12px） | 桌面拖拽更跟手。 |
| 松手完成阈值 `SLASH_MIN` | 净位移 `>= 44px`（按下点到当前点的直线距离，原 56px 累计位移）才切穿；不足 44px 回弹合拢 | 手抖绕路不再虚增进度/触发切穿；点按位移 <8px 仍触发原生 click 打开详情；认领后或位移>8px 的点击被抑制 420/320ms，避免误开。 |
| 慢滚不误切 | 慢速纵向拖动不认领；浏览器接管滚动并派发 `pointercancel` 清理手势；没有切卡 stage、不阻止滚动、不标记 | 实测 12 步×48ms 慢上滑：`scrollY=93`、p1 仍待取、无 stage、无 toast。 |
| 快划必切 | 纵向 5 步快速下甩：拖拽中 stage 立即出现并保持，松手后完成切卡；连续 3 次运行均通过 | 测试见 0.13.5。触屏横/斜向 12px 单步即认领，识别稳定。 |
| 点按/复制 | 位移 ≤8px 且未认领 → 原生 click 打开详情；详情内点按复制、按钮复制不受影响 | 实测触屏 tap 打开详情、鼠标 click 打开、复制 Toast 正常。 |
| 指针捕获 | 仅鼠标/触控笔调用 `setPointerCapture`；触屏依靠原始 target 与 window 监听 | 避免捕获影响触屏滚动与手写；触屏滚动手势由指针取消自然收尾。 |

#### 0.13.3 切卡跟随手指进程（核心改动；第七轮修订见 §0.14）

**状态机**：`pointerdown` 记录起点 → `pointermove` 达到认领阈值后 `createCutStage()`（固定切线 + 互补 clip 一次算好）→ 之后每次移动只更新张开量 `applyCutProgress` → 松手 `finishGesture` 判定：
- 净位移 `travel >= 44px` → `finishCut()`：立即喷礼花 + 两半 340ms 飞离掉落 + +280ms `commitMark(id)` + +120ms 清理 stage / 释放 cutSet；
- `travel < 44px` → `springBackCut()`：230ms 弹性合拢（`cubic-bezier(0.22,1.08,0.32,1)`），不标记、不喷礼花、卡片恢复可见；
- `pointercancel` → 同上合拢；`prefers-reduced-motion` 不建切片/不喷礼花，松手达标直接 `commitMark`。

**实时裂开实现（第七轮修订后）**：

1. **分层防重影**：`.cut-stage` 固定覆盖层（`position:fixed; inset:0; z-index:55; pointer-events:none; isolation:isolate; aria-hidden`）内含两片 `.cut-half`（fixed，位置/宽高=卡片矩形；外层只负责 2D `translate/rotate` + `border-radius:22px; overflow:hidden`，不加 `will-change`/`clip-path`）；每片内部 `.cut-face`（absolute inset 0，纯白底+inset 描边，只负责 `clip-path` 多边形裁切，不参与 transform，同时写 `-webkit-clip-path`）。原卡片先加 `.is-slashing.is-splitting`（`visibility:hidden`）再把 stage 挂到 body——任何一帧只有两片互补裁切的切片可见，原卡片不可见（保留在 DOM/无障碍树中）。另已移除 `.parcel-card:active { transform: scale(.994) }`，避免认领瞬间测量到缩放中的卡片矩形（之前会得到 356.78px 而非 358px，导致切片整体偏移）。
2. **固定切线 + 互补多边形**：认领时以手指起点（卡片局部坐标）为基点、认领时位移向量归一化为方向 `dir`，法线 `n=(-dy,dx)`；用 Sutherland–Hodgman 把卡片矩形裁成两个互补多边形（同一组交点、方向相反的半平面），分别写入 `.cut-face` 的 `-webkit-clip-path`/`clip-path` **一次**；整个拖拽期间直线不再重算（消除逐帧 clip 变化导致的 Safari 合成层错误/抖动，也保证两半始终共用同一条切线、合起来严丝合缝是一张卡）。2D 方向在 `createCutStage` 后固定。
3. **小幅张开**：`progress = clamp(travel / SLASH_FULL, 0, 1)`，`travel = hypot(x-startX, y-startY)`（净位移，不再累加路径抖动），`SLASH_FULL = clamp(cardWidth * 0.24, 78, 108)`（358 宽约 86px）；每片沿 ±n 平移 `progress * maxOpen`，`maxOpen = clamp(cardWidth * 0.026, 6, 10)`（约 9.3px/半，最大总缝约 18.6px），旋转 `±progress * 0.45°`（原 20px/半、1.6° 过大导致歪斜文字穿插）。只更新两片外层的 2D `transform`，无时间驱动：手指停住切片就停住（按住 350ms 数值/状态完全不变，仍 pending、无礼花）。
4. **刀光严格贴合切线**：认领后每次移动把手指坐标**投影到固定切线**（限制在两交点线段内）再 `addTrailPoint(..., now)`，TTL 170ms；轨迹发光由暖橙改为蓝白（`rgba(64,150,255,.30)` 外晕 + 白芯 + 蓝白头部光斑），与蓝白体系一致且贴合切缝；松手达标时沿整条切线从入点到出点补 7 个同时间点闪亮整道切缝，然后才喷礼花。
5. **松手达标飞离**：两半从当前 transform 用 WAAPI 飞离（法向 ±`max(70, 0.22W)` + 下坠 `max(130, 0.7H)`，额外旋转 ±3.5°，opacity→0，340ms）；+280ms `commitMark`（乐观更新/撤销/远端失败回滚沿用）；+120ms 移除 stage、恢复卡片类并释放 cutSet。整个切卡期间 `state.cutSet` 占用 id，阻止再次手势或打开详情。
6. **松手不达标回弹**：两半从当前 transform 回到 `translate(0,0) rotate(0)`（230ms，`cubic-bezier(0.22,1.08,0.32,1)`），+245ms 移除 stage；不标记、不弹礼花/Toast；420ms 内 click 被抑制，之后卡片可正常点击。
7. **性能/清理**：拖拽期间仅更新 2 个外层 `transform`（clip 静态、无非必要 layout 属性/布局读取；卡矩形在认领时缓存一次），无 rAF 循环；stage 清理时移除两片及类名、cutSet；克隆面 `aria-hidden` 不重复播报。自动庆祝也复用同一套切片结构与固定切线。

#### 0.13.4 同步发现「待取→已取」自动切卡 + 礼花 + 归档

**触发条件（只认真实状态迁移）**：`replaceParcelsFromRemote(next)` 清洗远端快照后，比较本地 `cur.status === 'pending'` 与远端 `np.status === 'picked'`（同 id）才视为迁移；手动 `commitMark` 已把本地置为 picked，后续同步 `picked→picked` 不再触发，撤销也不会重复弹。新出现/仅更新字段的包裹不会触发。

**是否播放**（同步完成那一刻）：
- 播放：页面未隐藏（`document.hidden === false`）、浮层关闭（`state.phase === 'closed'`）、当前在 **待取件页签**、当前人员筛选为「全部」或正好匹配该包裹账号、未开启减弱动态、且没有进行中的手动手势/切卡/自动队列、人员/加号菜单未打开。
- 不播放（直接归档为已取，不强制动画）：当前在「已取件」页签、筛选器选中了别人（不在当前列表）、页面不可见/后台、`prefers-reduced-motion`、浮层/菜单/手势期间（同步快照延后到下次）。
- 多件同时变化：按远端顺序进入 `autoCelebration.queue`，**逐个顺序播放**，串行无重叠（实测 p1→p2 两件：任意采样时刻 `.cut-stage` 最多 1 个，最终两件均归档，无手动 Toast）。

**队列时序（每件）**：
1. 同步命中后把远端 picked 快照放入 `autoCelebration.held`，本地包裹**暂保持 pending**（卡片留在列表、`state.cutSet` 占位阻止用户点击/划切/打开详情），`replaceParcelsFromRemote` 返回并 `renderList` 不变；其他非迁移变化正常应用。
2. 队列取出该件：若当前页签/筛选已不匹配 → `archiveHeld` 直接归档；卡片不在视口 → `scrollIntoView({block:'center'})` 平滑滚动并等 320ms（在视口内等 90ms）。
3. `startAutoCut`：沿卡片局部 `(0.44W, 0.54H)` 方向 `(1, -0.34)` 创建同款 `cut-stage`；rAF 310ms 内 `progress 0→1`，同时沿切线从入点到出点连续 `addTrailPoint` 画出自动刀光；手指无需参与。
4. 切到 100% 后 `finishCut` 触发礼花 + 两半 340ms 飞离掉落；+280ms `archiveHeld(id, {release:false})`（把本地状态设为远端 picked、重绘、写缓存）；+120ms 移除 stage / 释放 cutSet；再隔 150ms 播放下一件（队列空则结束）。自动归档不弹「已移入已取件」手动 Toast（不提供撤销；状态来自服务器）。
5. 队列/动画进行中：切换页签、切换人员筛选、打开人员/加号菜单、页面隐藏、宽度变化 → `flushAutoCelebrations()` 立即取消 rAF/定时器/当前 stage，把所有 held 项直接归档为 picked 并重绘、写缓存（不再强播）；`visibilitychange hidden` 同样 flush。`openDetail` 与新手势在 cutSet/activeCut/auto 占用期间被直接阻止（不会打断动画或打开详情）；`replaceParcelsFromRemote` 在浮层/手势/切卡/自动队列/菜单打开期间直接返回 false，远端变化延后到下次同步。
6. 同步保护保留：空数组/清洗为空仍返回 false，不覆盖 last-good 与取件码；若 held 项在后续快照中消失或恢复 pending，则移除挂起（下一次同步按真实状态处理）。

**原型演示/调试入口**（生产移除或仅 DEV）：
- `__KD__.simulateRemotePicked(['p1'])`：模拟同步发现 p1 由待取变已取并调用同一 `replaceParcelsFromRemote`；`__KD__.applyRemote(list)` 传完整远端列表；`__KD__.autoState()` 查看 active/queue/held/cutSet；`__KD__.flushAuto()` 手动触发中断归档。
- 说明：原型 `runSync` 仍只刷新同步时间（无真实远端差异）；Space 在真实同步成功后用清洗后的远端列表调用 `replaceParcelsFromRemote(remote)` 即可获得上述行为。

**Space 移植注意**：手动标记走本地写入接口，不要把乐观结果再喂给 `replaceParcelsFromRemote` 当成远端迁移；真实同步拿到的远端状态变化才触发；如果用户手动标记后远端确认 picked，本地已是 picked → 不触发；如果本地撤销且远端仍为 picked，下一次同步会触发自动庆祝（这也是真实迁移，可按产品决定是否加备注）。自动动画期间不要并发重绘列表；若必须刷新，先 flush。

#### 0.13.5 验证（Chromium 151，390×844）

- **Toast**：复制取件码提示底边距视口 22.0px（`cssBottom=22px`），恢复默认位置。
- **切卡跟随**：鼠标按下横移 18px 后出现 `.cut-stage`（p1 `is-slashing is-splitting`、原卡片隐藏、两片 transform 约 ±3.9px）；移到卡片 45% 处张开 ±19px+1.6°，按住 350ms 完全不变、p1 仍 pending、无 confetti/Toast；继续划到边缘仍保持；松手后 100ms 礼花 canvas 出现（canvas-confetti 390×844 z70）、两半 opacity 渐隐，550ms 后已标记 picked、stage 移除、Toast「已移入已取件」可撤销；撤销后 p1 恢复待取。
- **未划够回弹**：拖 34px 松手 → 230ms 内合拢、stage 移除、p1 仍 pending、无礼花/无「已移入」Toast；抑制期后正常点击打开详情。正常点按打开详情不受影响。
- **触屏阈值**（连续 3 次运行全通过）：慢速纵向上滑（12 步×48ms）→ 页面滚动 `scrollY=93`、无 stage、不标记；快速纵向甩动（5 步共 85px，约 17ms 首步）→ 拖拽中 stage 出现并保持，松手后切卡成功；触屏斜向 12px（dx12,dy8）→ 立即认领、松手不足 44px 回弹、不误开详情；触屏横向 96px → 拖拽中张开 ±19.7px，松手切卡成功；触屏 tap → 打开详情 `active=p1`。
- **自动庆祝**：`simulateRemotePicked(['p1'])` → 立即 held/active p1 但本地仍 pending、无 Toast；180ms 时 `.cut-stage[data-id=p1]` 正在沿对角线自动切开并有刀光；约 480ms 礼花喷发；约 1.0s 后 p1 归档 picked、待取剩 p2–p4、缓存同步 picked、`autoState` 清空、无「已移入」Toast。连续 `['p1','p2']` → stage 顺序 `p1 → p2`、任意时刻最多 1 个 stage、最终都 picked。已取页签调用 → p4 直接归档、无 stage；筛选 u2 时 p1（小明）直接归档无动画、p3（小满）动画播放；动画中切到已取页签 → flush 立即归档 p3、stage 移除；手动标记 p1 后再用相同远端数据 applyRemote → 不触发自动动画；`reducedMotion:'reduce'` → p1 直接归档、无 stage；`applyRemote([])` 仍不覆盖 last-good。
- 无 console/pageerror。

### 0.14 第七轮：真机切卡重影/歪斜/刀光错位修复（Safari/WebKit 兼容重点）

**真机录屏现象**：跟随切卡时两半出现严重重影错位——取件码/站名/单号/按钮像两张完整卡片错开叠在一起；切片旋转/错开过大、文字被切碎穿插；刀光与切线对不上。

**根因与修复**：

| 现象 | 根因分析 | 修复（已落地） |
|---|---|---|
| 两半像两张完整卡片重叠、双份文字/按钮 | 旧版把 `clip-path: polygon` 加在**带 `translate3d` + `rotate` + `will-change: transform/opacity` 的 `.cut-half`** 上，且多边形每帧变化；WebKit/Safari 对「同一合成层同时做 transform 与裁剪」存在兼容问题（裁剪失效/按错误坐标系应用/合成层未刷新），导致两片全量 `cut-face` 直接显示；Chromium 正常所以此前未发现。此外认领时卡片仍在 `:active scale(.994)` 过渡中，rect 测量为 356.78px（非 358），切片与布局错位约 1.2px。 | ① 拆分职责：外层 `.cut-half` 只做 **2D transform + border-radius + overflow:hidden**（移除 `will-change`、`translate3d`、`clip-path`）；内层 `.cut-face` 只做 **`clip-path`（同时设 `-webkit-clip-path`）**，不参与 transform；② 互补多边形只在认领时计算一次，拖拽期间 clip 静态；③ 移除`.parcel-card:active` 缩放，认领 rect 恒为 358×165.72；④ 先隐藏原卡片再加 stage。 |
| 切片旋转/错开过大、卡片歪斜变形 | 张开量基于累计路径 `g.dist`（手抖/绕路会快速到顶），每半最大 20px，旋转 1.6°，飞离旋转 6°；切线角度逐帧重算导致切片持续旋转摆动。 | 张开量改用**净位移** / `clamp(0.24W,78,108)`，每半最大 `clamp(0.026W,6,10)`≈9.3px（总缝≤18.6px），按住旋转仅 0.45°，飞离旋转 ±3.5°、法向 `0.22W`、下坠 `0.7H`；切线在认领时固定（过手指起点、沿认领方向）不再逐帧摆动；净位移 <44px 松手回弹。 |
| 刀光与切线对不上 | 旧版刀光直接连手指实际点（曲线），而切线是过起点的一条直线；手走曲线时两者分离；旧版暖橙光在白卡上也偏弱。 | 刀光点改为**手指在固定切线上的投影**（限制在两交点内），每次移动沿切缝推进；松手达标时沿整条切线闪亮全段；刀光改蓝白发光以匹配蓝白配色。自动庆祝同样沿 `cut.span` 绘制。 |
| 如何证明两半互补 | — | 单测脚本在 390×844 拖拽中读取两片多边形：面积 A+B = 25688.3+33639.5 = 59327.8 ≈ 卡片面积 59327.3；3780 个网格采样点 inside A / inside B 结果 `both=0, neither=0`；两片外层宽高严格 358×165.719；原卡片 `visibility:hidden`；切卡中无第三份可见卡片。 |
| 刀光对齐证明 | — | 拖拽中 `__KD__.trail()` 采样 7 个点，到切线最大垂直距离 **0.00003px**；自动庆祝 mid 帧 clip 为 `polygon(358px 21.32px, 358px 165.72px, 0px 165.72px, 0px 143.04px)`，轨迹沿同一条线。 |

**Safari/WebKit 兼容检查点（本轮重点，真机仍需按此复核）**：

1. **不要在同一元素上同时叠加 clip-path 与 transform/合成提示**：本轮已改为外层 transform（2D）+ 内层 clip-path + `-webkit-clip-path`；内层不设 `will-change`、`filter`、`opacity` 动画。
2. **圆角在外层**：`.cut-half { border-radius:22px; overflow:hidden; }` 负责外轮廓圆角，`.cut-face` 只做直边裁切与白底，避免用方形 polygon 切掉圆角或 Safari 对 `overflow+clip` 顺序的差异。
3. **裁剪多边形只在认领时写一次**：不在 pointermove 中修改 clip-path，规避 Safari 合成层裁剪不刷新/错位；每帧仅改外层 2D `transform`。
4. **2D transform**：拖拽/回弹/飞离统一用 `translate(x,y) rotate(deg)`（不用 translate3d），避免 Safari 为 3D 层单独建合成层时跳过/错用裁剪；回弹/飞离的 WAAPI keyframe 同样不含 translate3d。
5. **原卡片隐藏彻底**：先 `visibility:hidden`（不是 opacity 0）再加 stage；`.cut-stage` `isolation:isolate`，位于 blade canvas(60) 之下、内容之上（z-index 55）；原卡片 `:active` 缩放已移除。
6. **触屏 Pointer Events**：Safari 13+ 支持；`touch-action: pan-y` 保留；`touchmove` 非 passive 仅在认领后 preventDefault；仅鼠标/触控笔 `setPointerCapture`。
7. **自动庆祝**：复用同一固定切线/分层切片与蓝白刀光；rAF 仅更新张开 `transform` 与沿切线的刀光点（不更新 clip）。
8. **验证边界**：本机 Chromium 151 已通过互补面积/网格、无重复原卡、刀光距离 0.00003px、按住/回弹/松手飞离/自动庆祝全部用例；本机 WebKit 二进制缺系统库无法自动执行，**Safari 真机需按 INTEGRATION §9 清单复核**（重点：无重影双份、按住不歪斜、刀光贴缝；若仍有异常，优先检查内层 clip-path 是否被外层圆角裁剪覆盖，可临时去掉外层 border-radius/overflow 在真机对比）。

**其余成果保留**：蓝白配色与四地点色、顶部圆钮+加号添加、取件码提取/空同步保护/缓存 v3、自动庆祝队列与 flush 规则、松手完成/回弹、Toast 22px、详情转场与 20px 底距均保持；本轮只修订切卡切片渲染、手势进度/张开参数与刀光对齐。最终 `index.html` 约 218 KB（gzip 约 61 KB）。

---

### 0.15 第八轮：双人隐私 / 集中导入 / 详情申请审批

场景：两个人互相帮忙取快递，但保留隐私。规则定版：

- **可见范围**：自己的包裹详情全看。对方的包裹默认显示件数、取件地点、取件码、承运商与**快递单号（可复制，取件有时需要单号）**；只隐藏**物品标题与物流动态**（含 ETA）。所有状态（待取 / 运输中 / 派送中 / 已取 / 异常）一律脱敏，不能只脱敏待取件。
- **服务端脱敏**：在统一的视图装配层（getState / list / status / 到站推送 / widget 共用）按查看者身份剥离字段，前端不做隐藏逻辑；查看者身份来自平台验证的 viewer，不接受前端传参。对方包裹返回 `detailHidden=true`，稳定键用不透明 ID，不从单号派生。
- **申请审批**：按包裹申请查看详情；归属人在空间内待审批面板同意/拒绝，也可在聊天里点「同意 / 拒绝」按钮审批（按钮必须可点，不能只有文字提示）。同意后 24 小时有效、到期自动收回，归属人可提前撤销；拒绝/撤销/过期后可再次申请。申请者不能自己批自己的申请，只有归属人本人（或其 Muse 以归属人身份经共享空间）能审批。
- **通知送达**：空间后端没有直达对方 Muse 呈现按钮的同步通道，只能派后台任务经互联转告。任务简报必须写中性事实（「空间里有一条新的详情查看申请待处理，请查 listDetailRequests」），写成命令对方 Muse 执行审批的口吻会被安全审查拦下。送达以回执（ack）为准：派任务被接受 ≠ 已送达，未回执的通知定时重试（每分钟、间隔 ≥90 秒、最多 6 次），另有 2 分钟巡查兜底。自动推送不可靠时，申请者界面提供手动「提醒」按钮（60 秒冷却，失败不锁冷却、可立刻重点），旁边并排「撤销」按钮撤销自己的 pending 申请；两个按钮做小、只写两字。
- **结果通知**：顶部结果通知（已同意 / 已拒绝 / 权限已结束等）每条带关闭按钮，关闭状态按人持久化，刷新/换设备不再显示；待审批面板不可关闭，必须先同意或拒绝。通知排版两行：上行头像+文字+关闭，下行「提醒」「撤销」小胶囊，文字区给足最小宽度，不能被按钮挤成竖排。
- **集中导入与归属**：导入账号可由一个人集中操作（扫码 / cookie 导入 / 丰巢短信验证码都能代操作）；每次导入必须选归属人「这是谁的快递」（已有人员或新建姓名，标明是不是导入者本人），归属即划分权限。导入完成后引导邀请其他人共创空间，列出已添加人员与待邀请状态；对方加入后点「这是我」认领，认领后其名下包裹详情归本人全看、待审批申请转给本人。账号管理可改归属人。首次打开的空状态是「导入 → 归属 → 邀请」三步引导，不是空列表。
- **头像**：人员筛选按钮、菜单、卡片账号标、申请/审批界面预留对方 Muse 头像位；平台 viewer 目前不提供头像地址时回退姓名首字，不硬编码图片 URL，平台开放后自动显示真头像。

服务端 action 清单（名称小写化）：`getstate`、`list`、`status`、`sync`（`forNotify=true` 返回新增待取件供聊天推送并标记防重复）、`startlogin` / `polllogin`（淘宝扫码）、`importcookies`（cookie 导入，永不回显值）、`sendfengchaocode` / `loginfengchao`（丰巢短信）、`markpicked`、`deleteaccount`、`setaccountowner`、`claimperson`、`requestpackagedetail`、`listdetailrequests`、`decidedetailrequest`、`withdrawdetailrequest`、`reminddetailrequest`、`revokedetailgrant`、`dismissdetailnotice`、`ackdetailnotify`、`retrydetailnotifications`。所有 action 永不返回 cookie / token 值。

### 0.16 第九轮：切卡防误触

手指跟随裂开、松手礼花的机制保留（§0.13/§0.14），但触发阈值上调：释放完成距离由 44px 提到 88px，认领速度门槛同步提高，正常上下滚动不再误切；划不够松手仍弹性合拢回弹。自动庆祝（同步发现线下已取走）不受阈值影响。

### 0.17 第十轮：切卡方向锁定（取代 §0.16 的 88px 方案）

88px 门槛实测太不灵敏。页面只有纵向滚动手势、左右无人占用，改用业界标准解法：

- 卡片 CSS `touch-action: pan-y`：纵向滚动归浏览器原生处理，横向移动事件归组件，浏览器不在横划时抢手势发 `pointercancel`。
- 方向锁定（axis lock）：`pointerdown` 后先 undecided，移动约 8–10px 后判定一次——`|dx| >= |dy|`（可带约 0.8 的轻微横向偏置）锁横向进入切卡跟随裂开；否则锁纵向，立刻放弃切卡、绝不 `preventDefault`，页面正常滚动。锁定后本次手势不再重判，避免抖动。
- 切卡只认横向/斜横向，纵向快划不再触发（那是滚动）；卡片提示改为「横着划一下」。
- 松手双通道判定：划满约 48px 即完成；或快甩（速度 >= 0.5px/ms 且距离 >= 24px）也完成。不够则弹性合拢回弹。
- 横向锁定后才 `setPointerCapture`；`pointercancel` 时干净复位（合拢切片、不标记）。移动 <5px 仍是 tap，点开详情/点按复制不受影响；鼠标/触控笔同样走方向锁定，阈值约 8px。
- 切片、礼花、按住保持、自动庆祝归档逻辑不变。

### 0.18 丰巢接口被 WAF 拦截时的处理

丰巢接口（consumer.fcbox.com）对云端出口 IP 可能返回腾讯云 WAF 403 拦截页（家宽/移动网络正常）。这不是登录过期，处理原则：

- 同步诊断要分类：403/WAF 拦截、401/业务码登录过期、5xx、DNS/超时分开报，诊断信息脱敏（不带 token/手机号/取件码）。
- WAF 拦截时文案明确「丰巢拦截了云端网络，稍后自动重试（不用重新登录）」，不要误导用户重新短信登录；只有真登录过期才提示重登。
- 失败退避：WAF/拦截类至少 1 小时再试，连续失败 1h→2h→4h、封顶 6h；成功后恢复 30 分钟节奏。退避期间定时同步跳过丰巢（菜鸟照常），手动刷新也尊重退避并提示约几分钟后自动重试。频繁重试只会延长封禁。
- 保留 last-good 数据，不清空。
- 代理注意：空间后端在云端，够不到家庭局域网代理；家庭路由器代理入站若不走分流规则、全流量走默认节点，也绕不过 WAF。真要绕只能走家里机器中转查询，或等 WAF 自动解封（IP 封禁是临时性的）。

## 1. 方案结论

1. **转场路线：单元素持久化 FLIP（零克隆、零 View Transitions 伪元素）。**
   卡片和详情共用同一个 `heroHTML()` 组件；打开时不是克隆卡片，而是让唯一一份详情面板从卡片矩形「被拎起」：
   - 面板用 `transform: translate3d(...) scale(1.098 → 1)` 完成位移、居中、收窄（358 → 326px）；
   - 用 `clip-path: inset(0 0 bottom 0 round r)` 完成高度展开与圆角 22 → 32px；
   - 面板中的 `hero` 区域全程在场，和列表卡片在同尺寸、同位置、同圆角下严丝合缝；取件码、驿站名、快递公司+单号、账号头像/名称、状态、账号色条任一帧只有一份；
   - 收尾先隐藏浮层，再在同一个同步任务里恢复原卡片（或重绘列表），不会出现「最后一秒空白」。
2. **时长与缓动：** 展开 360ms，完整收起 360ms，中途反向按当前进度比例缩短（170–360ms，上限 360ms < 400ms）；缓动 `cubic-bezier(0.4, 0.4, 0.2, 1)`，平滑减速、无回弹、无夸张弹跳。
3. **帧率策略：** 逐帧只改合成友好的 `transform` / `opacity`（外加一条单层 `clip-path` 遮罩）；**不逐帧改** `width/height/top/left/border-radius`；详情正文不做透明度延迟（避免展开中途出现白色空板）；阴影层用 `scaleY` 跟随可见高度，不会在中途露出一截阴影板。
4. **两张页签同一套逻辑：** 待取件、已取件使用同一个 `heroHTML()`、同一个 `detailHTML()` 转场和同一个打开/关闭函数；已取件只是按钮文案、信息行和底部状态行不同。
5. **开源复用（响应 `USER-NOTE.md`）：**
   - **NumberFlow 0.6.2**（`number-flow` + `esm-env` 打包内联，MIT）：页签待取/已取数字滚动；
   - **canvas-confetti 1.9.4**（ISC）：划切礼炮彩带；
   - 刀光拖尾、手指手势、核心弹出转场、轻量 Toast 自研，原因、体积、许可与评估见第 2 节。

---

## 2. 开源选型论证（体积 / 许可 / 取舍）

> 体积均为本机实测：npm 包 minified 后字节数，及 `gzip -c` 后的字节数。`index.html` 成品约 140 KB（gzip 约 39 KB），其中 vendored 两个库及许可证约 45 KB（gzip 约 12 KB），其余为 HTML/CSS/应用 JS。

| 能力 | 采用 | 版本 / 许可 | 体积（min / gzip） | 理由 |
|---|---|---|---|---|
| 数字滚动（页签计数） | **NumberFlow**（`number-flow`，esbuild 打包为 IIFE 内联；含 `esm-env`） | 0.6.2 / MIT（`esm-env` 1.2.2 / MIT） | 15.8 KB / 5.2 KB | 成熟、无障碍、专为数字滚动设计；`<number-flow>` 自定义元素可直接在原生页使用；首次 `update()` 落值、后续值变化自动滚动。 |
| 礼炮彩带 | **canvas-confetti**（`confetti.browser.js` 内联） | 1.9.4 / ISC | 24.9 KB / 6.9 KB | 事实标准；粒子物理、DPR、Canvas 管理、`disableForReducedMotion` 都由库负责；比自研粒子更稳定、更耐看。它自建 Canvas，和刀光 Canvas 分离，互不抢 `clearRect`。 |
| 弹出式共享元素转场 | **自研单元素持久化 FLIP**（CSS Transitions，内联几何参数） | 项目代码 | 约 8 KB 应用 JS（含手势/列表/转场） | 见下方「为什么不用 View Transitions / GSAP Flip / Motion」。 |
| 刀光拖尾 | 自研轻量 Canvas 路径 | 项目代码 | 约 1.5 KB | 需求是一条随时间衰减的刀刃光带；canvas-confetti 不含拖尾，GSAP/Motion 只做补间不画路径；自研可精确控制 TTL、点数上限、空闲停 rAF。 |
| Toast | 自研极简 Toast（Sonner 交互范式） | 项目代码 | 约 0.8 KB | **Sonner 是 React 组件**，不能直接用于无框架单文件原型；原型里只保留一个底部胶囊 Toast（`role=status`、`aria-live=polite`、可带「撤销」动作、3.6s 自动消失）。**Space 是 React，集成时直接用 Sonner 替换**（见 6.4）。 |
| 划切/滚动/点击手势 | 自研 Touch + Pointer 双通道 | 项目代码 | 约 2 KB | 见下方评估。 |

### 2.1 为什么不用原生 View Transitions API / GSAP Flip / Motion

| 候选 | 许可 / 体积 | 不采用原因 |
|---|---|---|
| 原生 View Transitions API | 浏览器内建 | ① Safari 18+ 才有，覆盖不全；② 本需求重点不是「跨页面快照」，而是**唯一一份主元素持续在场，且中途反向从当前位置续飞**；VT 的伪元素快照在中断/反向、关闭时 root 与元素快照双重曝光方面很难稳定控制；③ 旧版尝试在 `::view-transition-*` 上叠加 WAAPI 做「拎起」导致全面重影；④ 文字拉伸需要逐元素 counter-scale 或交叉淡化，反而增加两套可见副本风险。 |
| **GSAP Flip 3.15.1** | GSAP core `gsap.min.js` 73.4 KB / 28.4 KB gzip；Flip 插件 25.6 KB / 9.7 KB gzip，合计约 **38.1 KB gzip**；Standard "no charge" license（免费商用，但非 OSI 开源） | Flip 的强项是「布局变化后自动计算首末态并补间」。它的默认路径会写 `width/height/top/left` 或通过 `scale`/clone/absolute 处理子元素，正是本任务要避开的布局属性动画和克隆双份问题；我们要的「面板整体 scale + clip-path 展开 + 主元素唯一」是单元素持久层，不需要布局 FLIP。为一个 360ms 转场引入约 38 KB gzip 的动画运行时，收益低、风险高。 |
| **Motion 15.x** | MIT；npm unpacked 约 1.13 MB；原生入口通常也要数十 KB gzip（随入口与 tree-shaking 变化） | `layoutId` 共享元素布局投影主要是 **Motion for React** 的高层能力；原生版没有等价的「持久面板 + clip 展开」开箱即用组件。引入它仍然要自己写几何、clip 和反向逻辑，且增加依赖体积。 |
| **@use-gesture/vanilla 10.3.1** | MIT；unpacked 39 KB（另有 core 依赖） | 能识别 drag/scroll，但「横向/斜向立刻划切、纵向慢拖让给滚动、纵向快甩才划切、点击打开、防幽灵 click」是一套和业务紧密耦合的手势仲裁；库的抽象反而需要额外配置与测试。当前自研手势约 2 KB，滚动/点击/键盘路径都有自动化验证。 |
| Floating UI / Sonner / Input OTP / NumberFlow React 等 X 帖组件 | MIT 等 | Floating UI 用于锚定浮层；本面板是固定居中悬浮，不是 anchor 定位，不需要。Input OTP 对应「丰巢验证码输入」，不在本次「卡片→详情转场」原型范围内。Sonner、NumberFlow 的 React 版在 Space 集成时直接采用（第 6 节）。 |

### 2.2 许可合规

- `index.html` 内联脚本前保留了 **NumberFlow MIT** 与 **canvas-confetti ISC** 的完整版权与许可声明；`esm-env` 的 MIT 版权声明也合并写在 NumberFlow 脚本头部。
- 如果 Space 构建里用 npm 安装这些包，则保留 `node_modules` 随构建产物的 LICENSE 即可；不要移除内联版本里的许可证注释。

---

## 3. 视觉规范速查

| 项目 | 取值 | 说明 |
|---|---|---|
| 背景 / 表面 | `#f2f5f9` / `#ffffff`；信息组 `#f7f9fc` | 浅灰蓝底 + 纯白卡（参考 X 视频蓝白体系）；无装饰渐变 |
| 文字 | `#1d2129` / `#5b6575` / `#65707f` | 对背景 14.75 / 5.39 / 4.60:1，对白 15.7 / 5.89 / 5.03:1 |
| 主色蓝 | `#1677ff`（按钮/强填充 `#0b67ec`，文字 `#0b5fd6`，tint `rgba(22,119,255,.10)`） | 白字在 `#0b67ec` 上 5.04:1；`#1677ff` 用于焦点/图标/选中 tint |
| 账号色（动态 6 色） | 玫红 `#c2255c`/`#9f1a48`；靛蓝 `#3b5bdb`/`#2f49b8`；青蓝 `#0b7285`/`#075b6b`；石墨 `#5c5f66`/`#3f4349`；莓紫 `#9c36b5`/`#7c2a91`；橄榄 `#5c7a1e`/`#466015`（tint 与 thumb 见 §0.6） | 色条/圆点用 color，浅底文字用 ink；按 accounts 的 `colorIndex` 轮转，不写死人名 |
| 地点标识（四类） | 菜鸟驿站 `#0f67e8` on `#e8f2ff`；丰巢柜 `#b45309` on `#fff2e0`；门卫室 `#5b3fd6` on `#efeaff`；家门口 `#0b7a6b` on `#e3f5f1` | 胶囊徽标 + 16×16 SVG 图标；对比度 4.50/4.55/5.72/4.64:1；不与账号色条/状态色混用 |
| 状态 | 待取 `#0f5cd1` on `#e8f2ff`；已取/成功 `#0f7b3f` on `#e7f6ed` | 状态胶囊 + 圆点；5.35:1 / 4.79:1；绿色只作成功/已取点缀 |
| 警示条 | `#9a5b00` on `#fff4e6` | 仅登录过期提示条；5.0:1 |
| 遮罩 / Toast | `rgba(15,23,42,.38)` + blur 9px；Toast `rgba(20,26,36,.92)` | 冷调深灰蓝，阴影统一 `rgba(15,23,42,…)` |


> 视觉是「iOS 系统应用」思路：暖灰底 + 实色白卡 + 单层柔和阴影 + 大标题 + 白底分段页签 + 人员筛选三段胶囊（账号色滑动块）+ 分组信息行 + 胶囊主次按钮。没有装饰渐变、流光边框、渐变文字、emoji 图标、复杂装饰图形。

---

## 4. 核心转场算法

### 4.1 DOM 结构（`index.html` 中 `#overlay`）

```html
<div class="overlay" id="overlay" hidden>
  <div class="scrim" id="scrim"></div>               <!-- 压暗 + 模糊，只动 opacity -->
  <button class="close-btn" id="closeBtn">×</button> <!-- 独立固定定位，不参与 morph -->
  <div class="morph" id="morph">                      <!-- fixed 0,0；transform-origin: 0 0；只动 transform -->
    <div class="morph-shadow" id="morphShadow"></div> <!-- 与面板同步 scale/opacity 的阴影层 -->
    <div class="clip" id="morphClip">                 <!-- clip-path: inset(... round ...) -->
      <article class="panel" id="panel" role="dialog" aria-modal="true" aria-labelledby="panelStation">
        <span class="accent-bar"></span>               <!-- 面板级色条：left:0; top:0; bottom:0，贴边无缝 -->
        <div class="hero">...</div>                    <!-- 与列表卡片完全相同的 heroHTML() -->
        <div class="detail">...</div>                  <!-- 分组信息、复制按钮、标记/已取件状态 -->
      </article>
    </div>
  </div>
</div>
```

### 4.2 共享元素为什么能逐像素接上

- 卡片与面板的 hero 均由 `heroHTML(p, opts)` 生成；所有 hero 内部尺寸不使用固定 px，而是容器查询单位：
  `--u: 0.3067485cqw`（即 `1 设计 px = 1/326 容器宽度`），`@supports not (container-type: inline-size)` 时回退 `1px`。
- `applySizes()` 在 390px 视口下固定：
  - 卡片宽 `CARD_BASE_W = 358`（左右各 16px）；
  - 面板宽 `PANEL_BASE_W = 326`（左右各 32px）；
  - **缩放比 `s0 = cardWidth / panelWidth = 358 / 326 = 1.09816` 为常数**；更窄/更宽视口（240–430px 栏宽）下卡片与面板宽度按 358:326 同比缩放，`s0` 仍为常数。
- hero 内部全部用 `cqw` 等比缩放，因此**面板 hero 在 `scale(s0)` 下与列表卡片逐像素同构**：
  - 卡片实际宽 358，面板 hero 设计宽 326，乘 1.09816 = 358；
  - 卡片高 165.72px，面板 hero 缩放后高 165.77px（0.05px 为浏览器 cqw 取整误差，肉眼不可见）；
  - 顶部/左侧完全对齐（本轮间距微调后实测 `left = 16px, top = 250.58px`，卡片与面板最终位置随之 1px 上移）。
- 列表卡片在浮层显示前加 `.is-source { visibility: hidden; }`，不改变布局、不响应点击；此时屏幕上唯一的 hero 就是浮层里的那一份，**不会重影双份**。
- 账号色条：列表卡片色条在 `.hero` 内贴左边缘；**面板色条是 `.panel` 的直接子元素**（`position:absolute; left:0; top:0; bottom:0; width: calc(4 * var(--u))`），横向严丝合缝贴住面板左边缘，纵向覆盖整个面板高度。起始帧被 `clip-path` 裁到卡片高度，视觉上等同卡片色条；结束帧贯穿整个悬浮面板，不会出现「色条与面板左边缘错开一条缝」，也不会中途断在 hero 底部。
- 详情正文（地址/营业时间/按钮等）在面板布局里位于 hero 之后，起始帧被 `clip-path` 完全裁掉，所以**不需要透明度延迟或位移延迟**；展开时正文内容跟随裁切边缘自然露出，杜绝「展开到一半白色空板」和「详情闪一下才出现」。
- 主元素清单（全部在 hero 中，全程只此一份）：
  1. 取件码 + 「取件码」小标
  2. 驿站名
  3. 快递公司 + 单号
  4. 账号头像 + 账号名
  5. 状态胶囊（待取/已取）
  6. 账号色条

### 4.3 几何与关键帧

设：

```text
C = cardRect（卡片视口矩形，来自 getBoundingClientRect()，锁滚动后测量）
Wp = panelWidth（面板设计宽度：358→326 等比）
Hp = min(panel.naturalHeight, vh - 58 - 16)        // 顶部为关闭按钮留 58，底部留 16
s0 = C.width / Wp                                  // 358/326 = 1.09816
r0 = CARD_RADIUS / s0                              // 22 / 1.09816 = 20.0335（局部坐标）
r1 = PANEL_RADIUS * Wp / 326                       // 32（390 宽时）
h0 = C.height / s0                                 // 面板局部坐标下的 hero 高度
clipBottom = Hp - h0                               // 初始裁切掉的底部高度
f0 = h0 / Hp                                       // 阴影层纵向压缩比
finalX = (vw - Wp) / 2
finalY = max(58, (vh - Hp) / 2 - 8)                // 居中，视觉中心略上移 8px
```

| 元素 / 属性 | 起始帧（t = 0） | 结束帧（t = 360ms） |
|---|---|---|
| `.morph` transform | `translate3d(C.left, C.top, 0) scale(s0)` | `translate3d(finalX, finalY, 0) scale(1)` |
| `.clip` clip-path | `inset(0 0 clipBottom 0 round r0)` | `inset(0 0 0 0 round r1)` |
| `.morph-shadow` transform / opacity | `scaleY(f0)` / 0 | `scaleY(1)` / 1 |
| `.scrim` opacity | 0 | 1 |
| `.close-btn` opacity / transform | 0 / `translate3d(0,6px,0) scale(.94)` | 1 / `translate3d(0,0,0) scale(1)` |
| 卡片 `.is-source` | `visibility: hidden` | 仍隐藏（浮层关闭时恢复） |

说明：

- `r0 = 22 / s0` 是「缩放补偿圆角」：`.morph` 整体被放大 1.098 倍，局部 20.03px 的圆角放大后正好是视觉 22px，与列表卡片圆角一致；
- `clip-path` 只改变遮罩，不触发布局；`border-radius` 不参与逐帧动画；
- `.morph-shadow` 与 `.morph` 同坐标系（在 `.morph` 内），额外做 `scaleY(f0 → 1)`，让阴影层的底边与当前被裁切面板的底边对齐。否则阴影层按完整 Hp 绘制，展开/收起中途会在面板下方露出一截灰色「阴影板」（原型迭代中实际出现过并已修复）；
- 起始帧面板内被裁掉的正文不在可见区域，不产生透明度闪烁；文字不拉伸（hero 内部比例始终一致，没有非等比缩放文字）。

### 4.4 时间线与缓动

```text
EASE = cubic-bezier(0.4, 0.4, 0.2, 1)
```

展开（360ms）：

| 属性 | 时长 | 延迟 | 说明 |
|---|---|---|---|
| `.morph` transform / `.clip` clip-path | 360ms | 0 | 同一缓动、同一起止时间，保证缩放与裁切完全同步 |
| `.scrim` opacity | 324ms | 0 | 压暗 + 模糊一起淡入；回程时改为线性 + 延迟，避免背景过早变亮 |
| `.morph-shadow` transform / opacity | 360ms / 324ms | 0 | 与面板可见高度同步 |
| `.close-btn` opacity / transform | 180ms / 240ms，延迟 130ms / 110ms | | 面板基本到位后出现，不抢主转场 |

收起（完整打开后 360ms）：

| 属性 | 时长 | 延迟 | 说明 |
|---|---|---|---|
| `.morph` transform / `.clip` clip-path | 360ms | 0 | 同一组端点、同一缓动，几何路径严格镜像 |
| `.scrim` opacity | 295ms + 36ms 延迟（线性） | 36ms | 背景保持压暗更久，面板快落位时才明显变亮 |
| `.morph-shadow` transform / opacity | 360ms / 324ms | 0 | 阴影随可见高度收拢 |
| `.close-btn` opacity / transform | 90ms / 160ms | 0 | 快速隐去 |

**中途反向（展开未完就点关闭/遮罩/Esc）：**

1. `closeDetail()` 读取当前 `getComputedStyle(morph).transform` 的矩阵，算出当前缩放 `s`；
2. `progress = clamp((s0 - s) / (s0 - 1), 0, 1)`；
3. 收起时长 `dur = clamp(360 * progress, 170, 360)` ms；
4. 把 `.morph`、`.clip` 等的 target 改回起始帧，CSS Transition 会**从当前 computed value 续飞**到卡片矩形，不会跳回起点，也不会重置为完整 360ms；
5. 若已经完整打开，`progress = 1`，`dur = 360ms`，与展开完全镜像；
6. 实测采样：在展开约 100ms 时调用关闭，缩放值从 `1.0619 → 1.0508 → …` 连续下降，无跳变（见第 8 节验证记录）。

**结束收尾（`finishClose()`）：**

```text
同一个同步任务内：
  1. overlay.hidden = true（浮层立刻消失）
  2. resetOverlay()（清空 inline 过渡/样式，释放面板内容）
  3. app 移除 inert / aria-hidden，解除滚动锁定
  4. 若有 afterClose 回调（例如详情里点「标记为已取件」）→ 先执行回调重绘列表；
     否则移除源卡片 .is-source，恢复可见并 focus() 源卡片
```

因为「隐藏浮层」「显示卡片 / 重绘列表」发生在同一帧提交前，**不存在最后一秒空白**，也不会出现卡片与浮层同时可见的重影帧。收起结束前最后时刻的浮层仍显示与被隐藏卡片逐像素一致的 hero（裁切已收拢到 hero 高度），所以列表出现时没有视觉跳变。

### 4.5 为什么不重蹈之前的坑

| 之前的坑 | 本版做法 |
|---|---|
| 克隆元素与真实元素同时可见 → 重影双份 | 零克隆；唯一 hero 在浮层中；源卡片在显示浮层前 `visibility: hidden` |
| 关闭时克隆继承隐藏状态 → 主要元素整段不可见、落回才弹出、最后一秒空白 | 关闭是同一份可见浮层向卡片矩形反向过渡，hero 全程可见；`finishClose` 在同一同步任务中隐藏浮层并恢复源卡片 |
| 给 `::view-transition` 伪元素叠加 WAAPI 拎起 → 全面重影 | 完全不用 View Transitions 伪元素 |
| 面板与卡片同宽同顶边 → 像原地展开 | 面板从卡片矩形出发，但终点收窄到 326px（卡片 358px）、缩放到 1、居中悬浮到屏幕中央，背景压暗+模糊、阴影加深，形成「被拎到空中弹出」的观感 |
| 逐帧 top/left/width/height 布局 → 帧率低卡顿 | 只动 transform / clip-path / opacity；面板宽度在打开前一次测量完成，动画期间无布局读写循环 |
| 详情正文延迟淡入 → 展开中途白色空板 | 正文不延迟淡入，由 `clip-path` 裁切自然揭示；同时阴影按可见高度收拢 |
| 色条与面板左边缘错位 | 面板色条是 `.panel` 直接子元素，`left:0; top:0; bottom:0`，随同一 `clip-path` 裁切，任何一帧都贴边 |
| 取件码区域透出幽灵「已取件」按钮 | 底部操作全部在正常文档流内（`.detail` flex 列），没有绝对定位按钮叠在取件码区域；面板裁剪保证未露出部分不可见、不可点击 |

---

## 5. 关键参数表

> 原型中这些常量集中在 `index.html` 应用脚本顶部（`DUR_OPEN`、`DUR_CLOSE`、`CARD_BASE_W`、`PANEL_BASE_W`、`CARD_RADIUS`、`PANEL_RADIUS`、`EASE` 等），便于集成时原样迁移。

| 参数 | 原型取值 | 说明 / 建议范围 |
|---|---|---|
| `DUR_OPEN` | `360ms` | 展开时长；需求建议 340–380ms、上限 400ms |
| `DUR_CLOSE` | `360ms` | 完整收起时长；从打开态关闭时与展开镜像 |
| 中途反向时长 | `clamp(round(360 × progress), 170, 360)ms` | `progress` 由当前 `morph` 缩放反推 |
| `EASE` | `cubic-bezier(0.4, 0.4, 0.2, 1)` | 柔和减速；若想更「iOS sheet」可试 `cubic-bezier(0.32, 0.72, 0, 1)`，但起始更冲，需真机对比 |
| `CARD_BASE_W` / `PANEL_BASE_W` | `358px` / `326px`（390 视口） | 面板比卡片窄 32px，两侧各多 16px 留白；`s0 = 358/326 = 1.09816` |
| `CARD_RADIUS` / `PANEL_RADIUS` | `22px` / `32px`（基准宽度下） | 面板圆角按 `Wp/326` 等比；起始 clip 圆角 `r0 = 22/s0` |
| `topReserve` / `bottomReserve` | `58px` / `16px` | 顶部给关闭按钮留位；面板过高时内部滚动 |
| 面板居中 | `finalY = max(58, (vh - Hp)/2 - 8)` | 视觉中心略上移 8px |
| 阴影层 | `scaleY(f0 → 1)` + 三层 box-shadow，opacity 0→1 | 阴影随可见高度收拢，避免中途露出阴影板 |
| 遮罩 | `rgba(28,22,17,.36)` + `blur(9px) saturate(1.04)` | 展开 opacity 324ms；收起 295ms 线性 + 36ms 延迟 |
| 关闭按钮 | 36px 视觉 + `::after` 扩到 44px 热区；`left = finalX+Wp-36`，`top = finalY-46` | 与面板右边缘对齐，位于面板上方 10px |
| 关闭触发 | 关闭按钮 / 点遮罩 / `Escape` / 展开中来电中断（`resize` 宽度或大幅高度变化立即收尾） | 收起中忽略重复触发 |
| 划切阈值 `SLASH_MIN` | `56px` | 屏幕像素；短于该距离的划切取消，不标记 |
| 触屏横向/斜向认领 | `|dx| >= 12px` 且 `|dx| > 0.82|dy|` | `touch-action: pan-y`；认领后 `touchmove.preventDefault()` |
| 触屏纵向认领 | `dist >= 20px` 且 `elapsed <= 220ms` 且平均速度 `>= 0.8 px/ms` | 仅快速甩动才认领；慢拖让给页面滚动 |
| 鼠标/触控笔认领 | `dist >= 12px`，任意方向 | Pointer Events + 捕获；需达到 `SLASH_MIN` 才切 |
| 手势后点击抑制 | `420ms`（划切）/ `320ms`（位移但不切） | 同时在新 `pointerdown` / `touchstart` 时立即清零，避免幽灵 click 或误伤下一次点击 |
| 卡片离场 | `190ms`，`translateY(12px) scale(.962)` + opacity 0 | 结束后 `commitMark`；`cutSet` 期间禁止再开新卡片/新手势 |
| 切水果提交延迟 | `175ms` | 先播刀光/离场，再改状态与重绘列表 |
| 刀光拖尾 | TTL `170ms`；最多 64 点；DPR ≤ 2；空闲自动停 rAF | Canvas `#fx`，只画拖尾；`lighter` 叠加暖橙光晕 + 白芯 |
| 礼炮（canvas-confetti） | 3 发扇形共 54 片（24 / 15 / 15），`scalar: 1.0`，`ticks: 170`，`gravity: .95`，`zIndex: 70` | 颜色：账号色、暖金、奶油、玉绿、白；`disableForReducedMotion: true` |
| 数字滚动（NumberFlow） | 用于 2 个页签计数 + 3 个人员筛选计数；值变化才 `update()` | `--number-flow-mask-height: 0.18em`；不支持 CSS `round()` 时降级文字 |
| Toast | 3.6s 自动消失；`min-height: 46px`；`z-index: 80` | 可携带「撤销」动作；打开详情时自动隐藏当前 Toast |
| 滚动锁定 | `html/body.is-locked { overflow: hidden }` + 记录/恢复 `scrollY` | 记录位置后在收起结束恢复；并阻止浮层非滚动区域的 `touchmove` |
| 人员筛选条 `.people` | 高 44px、padding 2、圆角 14、三等分（grid 1fr×3）、白底 0.62 + 0.5px 描边；`margin-bottom:10px` | 见 §0.1；旧 `.filters/.chip` 已移除 |
| 人员滑块 `.people-thumb` | 局部 `left:2; top:2; w:calc((100%-4px)/3); h:40; r:12`；`translate3d(0/100%/200%)`；`280ms transform + 220ms background-color` | 全部 `#1d1915` / 小明 `#a84f2d` / 小满 `#20695b`；激活字白、点白、计数胶囊 `rgba(0,0,0,.20)` |
| 人员按钮 / 计数 | 按钮 40px + `::after inset:-2px 0` 扩到 44px 热区；计数胶囊 20px 高、NumberFlow 滚数；`aria-pressed` + 动态 `aria-label` | 计数 = 当前页签 × 该人员（待取页签下即各自待取件数；已取页签下为各自已取件数） |
| 列表切换淡入 | `listIn 220ms var(--ease)` **仅 opacity 0→1** | 不再 translateY，避免切换后立即点卡片时测量到偏移矩形 |
| 详情底部内边距 | `.detail` 默认 `flex:0 0 auto`，padding-bottom `calc(20 * var(--u))`（390 宽=20px；375=19.16；360=18.31；320=16.09） | 面板高度 `height:auto`，`Hp = naturalH`；只有 `naturalH > maxH` 才 `is-scroll` + 固定高度 |
| 面板滚动 | `maxH = max(240, vh - 58 - 16)`；`scrollable = naturalH > maxH + 0.5`；滚动时 `Hp=maxH`、`.panel.is-scroll .detail{flex:1 1 auto;min-height:0;overflow-y:auto}` | 实测待取 409.58 / 已取 407.58 高，末控件距底 20.00px，非滚动时 detailScroll==client |
| 视口尺寸 | 卡片宽 `min(358, min(vw,430) - 32)`；面板宽等比；240px 下限 | 390 宽时卡片 358、面板 326；360 宽时卡片 328、面板 298.7 |
| 本地缓存 key / schema | `kd.cache.v2`（schemaVersion 2）、`kd.ui.v1`（v 1） | 见 §0.5；缓存损坏/版本不符时丢弃并回到种子/默认状态 |
| 缓存软过期 / 自动同步 | `CACHE_SOFT_TTL = 10 min`；首屏后 `500ms` 静默同步；可见时每 `60s` 检查 | 隐藏页签不请求；`syncedAt` 更新但数据无差异不重绘 |
| 手动刷新冷却 | `SYNC_COOLDOWN_MS = 30s`；`inFlight` 单飞 | 冷却内「刚刚已更新」；网络失败保留缓存并 Toast 错误 |
| 乐观写入失败回滚 | mock 远端 `320ms`；按 `pickedAt stamp` 判断是否仍可回滚 | Space 以真实接口替换；建议加 pending 标记/outbox 重试 |
| 登录过期提示 | `loginState='expired'` → 保留 last-good + `#syncBanner`；缓存写 `loginState:'expired'` | 刷新后仍提示；成功同步/重新登录后消失 |
| 平台色 / 账号色 | 菜鸟 `#2b4a88/#e9eef9`、丰巢 `#783e5e/#f4e9f0`；小明 `#be5f3a/#f8ece5`、小满 `#2e7c6c/#e7f2ee`；滑块 `#a84f2d/#20695b` | 详见 §0.4；平台色不用于按钮/滑块/状态 |
| 圆角/尺寸单位 | hero/panel 内 `cqw`；`1 设计 px = 0.3067485cqw` | 旧浏览器不支持 `container-type` 时回退 1px（会有轻微首帧尺寸差） |

---

## 6. 移植到 Space（React/TS）的步骤

> 下面按「Space 前端是 React + TypeScript、数据来自现有快递同步链路」的常见形态编写；如果实际目录结构不同，按职责映射即可。**关键原则：转场几何逻辑不依赖 React 渲染，浮层必须挂在页面根 Portal，而不是列表项内部。**

### 6.1 建议模块拆分

| 原型中的部分 | Space 目标文件（建议） | 迁移说明 |
|---|---|---|
| CSS tokens、基础样式、`.hero`、`.panel`、`.overlay` 等 | `src/features/kuai-di/kuai-di.css`（或 CSS Modules） | 保留类名/变量最省事；如用 Tailwind，把 §3/§5 的 token 映射为 theme，不要把 `cqw` 改成 px |
| 人员筛选 `.people` + `facetCounts(tab)` | `<PeopleFilter value={filter} onChange={setFilter} counts={facet} tab={tab} />` | 三等分胶囊 + 滑动色块（280ms）+ NumberFlow 计数；`filter` 存在页面/Feature 顶层，不随 tab 重置；`facetCounts(tab)` 待取/已取各自按人员计数，菜鸟+丰巢合并 |
| 详情高度贴合 | `.detail { flex:0 0 auto }` + `openDetail` 的 `scrollable/Hp` 逻辑 | 非滚动保持 `height:auto`；只有 `naturalH > maxH` 才给固定高度并加 `.is-scroll`；底部 padding 只保留 20px，禁止对 `.detail` 设 `flex:1` 撑满或给面板加 `min-height` |
| `heroHTML()` | `<Hero parcel={vm} mode="card" \| "panel" />` | 唯一共享主角组件；`mode="panel"` 时给站名 `id="panelStation"`、给取件码/单号加复制按钮语义；列表卡片用整卡点击，内部不放可聚焦元素 |
| `detailHTML()` | `<ParcelDetailPanel parcel={vm} ... />` | 无物流轨迹；信息组（驿站地址 / 营业时间 / 更新时间或取件时间）+ 复制按钮 + 标记已取/已取件状态行；所有操作在正常流内，不绝对定位到 hero |
| 本地缓存 / 同步状态 | `lib/parcelCache.ts` + `useParcelSync()` | 缓存键/校验/软过期/登录过期状态；首屏同步读缓存、后台静默 revalidate；可见性驱动与手动刷新冷却；登录过期保留 last-good 并渲染提示条；Space 可替换为 SWR/React Query persist + IndexedDB |
| 人员筛选 | `<PeopleFilter />` | 见 6.1 增补行；计数 `facetCounts(state.tab)`；选中态、滑块、空状态跳转保持筛选 |
| `openDetail` / `closeDetail` / `finishClose` | `useParcelTransition()` 或 `ParcelTransitionController` 类 | 几何测量、CSS Transition 起止态、中途反向、滚动锁、焦点管理、计时器全部放这里；通过 `ref` 操作 DOM，或用命令式 controller + 三个 refs |
| `renderMeta` / `renderList` / `commitMark` | `useParcels` store / React state + 派生 selector | 状态从单一 `parcels` 派生；`activeId`、`tab`、`filter`、`afterClose` 分别存放。列表用 `key={parcel.id}` |
| 划切手势 + Canvas 刀光 | `useSlashGesture` + `<BladeCanvas />` | 事件委托在列表容器；按 §5 参数照搬；保证清理 window/touch 监听与 rAF |
| `fireConfetti` | `lib/confetti.ts` | `canvas-confetti` 官方包 + 相同参数；在组件卸载/页面切换时清理（库内部 Canvas 可复用） |
| 自研 Toast | **Sonner** | `npm i sonner`；把 `showToast / toastAction` 替换为 `toast('已移入已取件', { action: { label: '撤销', onClick } })`；CSS token 对齐本页（圆角 999、半透明深色、底部安全区偏移） |
| 内联 NumberFlow / canvas-confetti | npm 依赖 | React 集成时**删掉 vendored 内联脚本**，改为 `@number-flow/react` / `number-flow`、`canvas-confetti`；只保留 `USER-NOTE.md` 推荐路线 |
| `window.__KD__` | 删除或仅在 `import.meta.env.DEV` 暴露 | 供原型自动化测试使用；生产不要保留 |

### 6.2 数据映射（与 `kuai-di-login` 字段对齐）

已知后端字段（来自 `kuai-di-login/README.md`）：

- `logisticsStatus`：`AGENT_SIGN` = 待取件；`SIGN` = 已签收；
- `logisticsStatusDesc`：`待取件` / `已签收`；
- `packageStation.showAuthCode == true` 时才读取 `packageStation.authCode` 作为取件码；
- 已签收包裹的 `authCode` 是历史值，**不写入 `pickupCode`**（原型为保持两页签转场主元素一致，在 mock 已取件里填了虚构的历史取件码；真实数据没有取件码时，`code` 传空，`heroHTML` 显示 `—`，复制按钮提示「暂无取件码」，不要伪造取件码）。

建议的 `ParcelVM`：

```ts
type ParcelStatus = 'pending' | 'picked';
type AccountKey = 'fu' | 'mei';
type BrandKey = 'cainiao' | 'fengchao';

interface ParcelVM {
  id: string;                 // 稳定 id：对 (account, mailNo/companyCode) 哈希，不要用列表下标
  account: AccountKey;
  brand: BrandKey;
  station: string;            // 驿站/丰巢柜展示名
  address: string;
  hours: string;
  code: string;               // 待取：仅 showAuthCode===true 时的 authCode；已取：可空字符串
  courier: string;
  tracking: string;
  status: ParcelStatus;
  updatedAt: number;          // epoch ms
  pickedAt: number | null;    // 本地标记已取的时间（或后端签收时间）
}
```

映射规则（建议放到 `normalizeParcels.ts` 并单测）：

```ts
const status: ParcelStatus =
  raw.logisticsStatus === 'SIGN' || raw.logisticsStatusDesc === '已签收' ? 'picked' : 'pending';
const code =
  status === 'pending' && raw.packageStation?.showAuthCode === true
    ? String(raw.packageStation.authCode ?? '').trim()
    : '';
```

- 只展示姓名字段，不展示手机号；若后端返回手机号，映射阶段直接丢弃；
- 所有字符串做 `trim()`、长度截断与 HTML 转义（React 默认转义，原型 `esc()` 同理）；
- 待取排序：`updatedAt` 倒序；已取排序：`pickedAt / updatedAt` 倒序；
- 同一 `id` 在待取与已取之间只会存在一条记录，避免「两边同时出现同一包裹」。

### 6.3 转场迁移的最小步骤

1. **复制 CSS 变量与结构样式**：`--card-w`、`--panel-w`、`--card-radius`、`--panel-radius`、`--ease`、`.hero`、`.panel`、`.overlay`、`.morph`、`.morph-shadow`、`.clip`、`.scrim`、`.close-btn`、`.detail`。`cqw` 单位保持原样。
2. **渲染浮层 Portal**：在应用根（如 `App.tsx` 的 `createPortal(..., document.body)`）放一个常驻但 `hidden` 的 overlay，结构照 §4.1；`.panel` 内容由 React 按 `activeParcel` 渲染。
3. **实现 transition hook/controller**：把 `openDetail` / `closeDetail` / `finishClose` / `resetOverlay` 的几何计算与计时器搬运过来；差异点：
   - React 中 `panel.innerHTML = detailHTML(p)` 改为 setState 后 `flushSync` 或在 `useLayoutEffect` 里测量面板高度（确保在绘制前完成初始 transform/clip 设置）；
   - 给 `morph / clip / shadow / scrim / closeBtn` 加 refs；用 `useLayoutEffect` 或 `requestAnimationFrame` 确保「初始帧 → 目标帧」之间有一次样式刷新（原型用 `void morphClip.offsetWidth` 强制回流一次）。
4. **列表卡片**：`<article role="button" tabIndex={0} className={...} onClick={...} onKeyDown={...}>` + `<Hero mode="card" />`；打开时给源卡片加 `.is-source`（ref 或 state `openSourceId`）。
5. **图表/数字**：页签数字用 `<NumberFlow value={count} />`（`@number-flow/react` 或直接使用内联的自定义元素）；摘要文本可保持普通文本。
6. **交互接入**：
   - 复制：`copyText` → `toast.success`；
   - 详情「标记为已取件」：调 `closeDetail({ afterClose: () => markPicked(id) })`，关闭动画结束后再切换 tab 数据并弹彩带/撤销 Toast；
   - 划切：接入 `useSlashGesture` + `BladeCanvas`；标记成功用 store 的乐观更新或等接口成功再移动，失败则回滚并 Toast「操作失败，请重试」；
   - 刷新按钮：改为触发已有同步逻辑（SWR mutate / IPC），不要只弹「已是最新」。
7. **清理**：卸载时移除 `resize` / `matchMedia` change / `keydown` / `pointer*` / `touch*` 监听，取消 rAF、close/open/toast/flash 计时器，隐藏 overlay，恢复 `html/body` 锁滚动类名。
8. **测试**：见第 8 节清单；Safari 真机必测（本次环境缺 WebKit 系统库，未能在 WebKit 中自动执行）。

### 6.4 React 集成代码骨架（示意）

```tsx
// ParcelDetailPortal.tsx（示意，省略样式 import；NumberFlow 在页签计数处使用，confetti 在 lib/confetti.ts 中封装）
import { createPortal } from 'react-dom';
import { toast } from 'sonner';
import type { ParcelVM } from './types';
import { useParcelTransition } from './useParcelTransition';

export function ParcelDetailPortal({ vm, onMarkPicked }: { vm: ParcelVM | null; onMarkPicked: (p: ParcelVM) => void }) {
  const {
    overlayRef, scrimRef, closeRef, morphRef, shadowRef, clipRef, panelRef,
    open, close, isOpen
  } = useParcelTransition();

  // 打开示例：open(cardEl, vm, () => { ... })；具体由父组件通过 ref/controller 调用
  // 详情内标记已取：关闭动画结束后再提交状态与礼炮
  const mark = () => {
    if (!vm) return;
    close({
      afterClose: () => {
        onMarkPicked(vm);
        toast('已移入已取件', {
          action: { label: '撤销', onClick: () => { /* undo store */ } },
        });
        // confetti 调用见 lib/confetti.ts（参数同 §5）
      },
    });
  };

  return createPortal(
    <div className="overlay" ref={overlayRef} hidden>
      {/* ...scrim / close / morph / clip / panel... */}
    </div>,
    document.body
  );
}
```

> Sonner 的 `toast` 默认渲染在它自己的 Toaster 区域；请在应用根部放一次 `<Toaster position="bottom-center" />`，并用 CSS 变量对齐本页的圆角、深色半透明胶囊与安全区偏移。`@number-flow/react` 的安装以 Space 当前 React 版本为准；如果 Space 停留在 React 18，可用 `number-flow` 自定义元素或 `@number-flow/react` 兼容版本。

### 6.5 与现有同步/Linux 主机方案的衔接（只说明，不改 `kuai-di-login`）

- 按 `kuai-di-login/README.md` 的建议，**方案 B（2.5 主机登录 + 每 10–30 分钟 `sync` 推送）** 比云端直连 MTOP 稳定；Space 应只消费清洗后的 `parcels.json` 快照，而不是让每个用户/每个标签页直连菜鸟。
- 登录态过期、Cookies 重新扫码、MTOP 重签重试等仍留在 `kuai-di-login`；Space 只展示「最后同步时间 / 登录已过期」状态，不接触 cookie。
- 具体优化清单（同步去抖、登录过期、丰巢发码冷却、错误文案、数据清洗）见 `CODE-REVIEW.md` 第 3 节，按收益与风险排序。

---

## 7. 兜底与降级

| 场景 | 行为 |
|---|---|
| 不支持 View Transitions API | 无影响：本实现不依赖 VT；所有支持 CSS Transitions + `clip-path` 的现代浏览器均可运行 |
| `prefers-reduced-motion: reduce` | 打开/关闭变为瞬时（无位移/缩放/裁切/滚动动画）；礼炮不发射；刀光不绘制；卡片离场跳过；CSS 动画/过渡统一压到 0.01ms；`NumberFlow` 自行遵循用户设置；键盘/点击仍可标记已取（详情按钮立即可用） |
| `prefers-reduced-transparency: reduce` | 遮罩、关闭按钮、Toast 去掉 `backdrop-filter`；遮罩加深为 `rgba(28,22,17,.54)`；关闭按钮/Toast 改实色底 |
| 不支持 `backdrop-filter` | 自动退化为纯压暗遮罩（背景仍可见，不影响可读性） |
| 不支持 `container-type` / `cqw`（旧 Safari） | CSS 回退 `--u: 1px`；功能正常，起始帧首帧 hero 字体比例可能有约 10% 的尺寸差（仅旧浏览器）；建议 Space 的最低系统版本与现有页面保持一致；若必须支持 iOS 15，可把 `--u` 改为 JS 计算的 `px` 值 |
| 旧浏览器不支持 CSS `round()` 或 NumberFlow 初始化失败 | 页签计数直接文字显示（`flowSupported` 检测失败时不调用 `update()`）；不影响功能 |
| `navigator.clipboard` 不可用 / 权限失败 | 降级 `document.execCommand('copy')` 隐藏 textarea；再失败 Toast「复制失败，请长按选择文本」 |
| 不支持 `inert`（很旧 Safari） | `aria-hidden` + 焦点陷阱 + 遮罩事件拦截仍在；焦点不会落到后台列表 |
| 面板内容超过可用高度（小屏横屏、大字号） | `Hp` 被夹到 `vh - 58 - 16`，`.detail` 内部滚动（`overflow-y: auto`、`overscroll-behavior: contain`）；关闭按钮固定在面板上方，仍可点击 |
| 展示态遇到视口宽度变化 / 旋转 | `resize` 的 rAF 回调立即执行 `finishClose()`（不播放半截动画），按新宽度重算 `--card-w` / `--panel-w` 并重绘列表；仅高度变化（iOS 地址栏伸缩）且浮层关闭时不重绘列表 |
| 动画中途反向 | 见 §4.4；从当前位置续飞；最短 170ms、最长 360ms |
| `localStorage` 不可用 / 配额满 | 所有读写 try/catch 静默降级为内存态；页面可用，刷新后回到种子 mock；Space 无缓存时显示骨架屏再加载 |
| 登录态过期 | 保留 last-good 缓存并显示 `#syncBanner`；刷新后仍保留；手动/自动同步返回 `AUTH_EXPIRED` 不清空列表；重新登录成功或 `restoreLogin` 后恢复 |
| 远端写失败（标记已取件） | 乐观更新后若同 stamp 仍为 picked 则回滚并 Toast；撤销后迟到失败不覆盖；Space 建议叠加 outbox 重试与幂等键 |
| 页面隐藏 / 计时器延迟 | 关闭结束用 `setTimeout(dur + 45ms)` 收尾；即使计时器被后台节流，CSS Transition 已按真实时间完成，回到前台后首帧即完成收尾；`openTimer` 仅用于切换 `phase` 供反向时长判断 |

---

## 8. 验证记录（本机自动化）

环境：Chromium 151（Playwright `chromium-1234` 构建，headless，390×844 / DPR 2 / touch 模拟），本机 **WebKit 二进制缺少系统库，未能执行 Safari/WebKit 自动化**；iPhone 真机表现仍需按 §9 清单确认。

已验证项：

- **首屏结构**：390×844 下卡片 3 张（待取全部）；待取/已取页签分别 3 / 6；筛选 小明/小满 正确；空状态（例如小满待取清空后）展示「查看已取件」按钮；桌面 1280×900 居中栏不破版；375×812、360×780 等比缩放；844×390 横屏面板内部滚动且关闭按钮可点。
- **共享元素连续性**：
  - 打开 t=0：`morph` matrix = `matrix(1.09816, 0, 0, 1.09816, 16, 250.578)`；面板 hero 缩放后 `left=16, top=250.578, width=358, height=165.77`；列表卡片 `left=16, top=250.578, width=358, height=165.72`；
  - 打开/关闭冻结帧检查：t=0 与列表画面视觉一致；收起 360ms 时最后一帧仍为卡片形态，`finishClose` 后列表截图与初始列表逐像素一致（mock 时间文本相同的条件下 diff=0）；
  - 中途反向：展开中关闭后采样 rAF 序列，缩放/位移连续无跳变；最终 `overlay.hidden=true`、`phase=closed`、源卡片可见。
- **动画属性**：`document.getAnimations()` 在展开/收起期间仅有 `transform`、`opacity`、`clip-path`（另有 NumberFlow 内部数字滚动）；不存在 `width/height/top/left/border-radius` 过渡。
- **帧率抽样**（headless Chromium，一次完整展开 + 收起 941ms）：57 个 rAF 帧，平均 16.51ms、中位 16.7ms、p95 16.8ms、1 帧 > 20ms；`LayoutCount` +6（包含打开测量、锁滚动、关闭收尾），`ScriptDuration` 约 9ms。此为无 GPU headless 环境的参考值，不等同于 iPhone 实测；真机请用 Web Inspector Timelines 复核 `clip-path` 与 `backdrop-filter`。
- **手势**：CDP touch 横向划切成功标记；快速纵向甩动成功标记（任意方向）；慢速纵向拖动只滚动不触发划切（`scrollY` 增加、卡片保留）；触屏手势结束后无幽灵打开详情；鼠标拖拽划切 + 刀光 + canvas-confetti 正常。
- **状态一致性**：详情按钮「标记为已取件」→ 收起动画结束 → 待取减少、已取增加、NumberFlow 数字滚动、Toast 带「撤销」；撤销后数量与卡片恢复；筛选/页签切换计数与摘要同步；滚动位置 220px 在打开/关闭后保持 220px。
- **键盘与无障碍**：卡片 Enter 打开；焦点进入关闭按钮；Tab 顺序为 关闭 → 取件码（可回车复制）→ 单号（可空格复制）→ 复制取件码 → 复制单号 → 标记为已取件 → 循环回首；Escape 关闭后焦点回到原卡片；`role=tablist/tab/tabpanel` 与方向键/Home/End 可用。
- **降级**：`reducedMotion: 'reduce'` 下点击卡片后 60ms 内 `phase=open`、面板已处于最终位置、无过渡；关闭瞬时；遮罩/关闭按钮/Toast 的 reduced-transparency 样式已定义。

### 8.1 第二轮追加验证（人员筛选 / 底部留白 / 立即点击）

- **人员筛选**：390×844 初始 `全部 3 / 小明 2 / 小满 1`；滑块位置 x=18/136/254，宽度 118；筛选 小明 后列表 `p1,p3`，列表头「小明 · 2 件待取」，摘要「小明 · 待取 2 件 · 已取 3 件」，页签计数 `2/3`；切 已取件 后滑块仍在 小明（x=136），人员计数 NumberFlow 变为 `6/3/3`，页签计数 `2/3`，列表 `p5,p7,p9`，列表头「小明 · 3 件已取」；再切回待取人员条计数回 `3/2/1`，筛选仍为 小明。
- **筛选保持与空状态**：筛选 小满 → 标记其唯一待取件 → 列表空状态「小满没有待取件 / 驿站里暂时没有新的快递。/ 查看已取件」，人员计数 `2/2/0`、页签 `0/4`、摘要「小满 · 待取 0 件 · 已取 4 件」，`data-active` 仍为 `mei`；点「查看已取件」→ tab=picked、filter 仍 mei、人员计数 `7/3/4`、列表 `p2,p4,p6,p8`；点 Toast「撤销」→ 计数恢复 `3/2/1`、p2 回到待取；切回待取列表 p2，筛选仍 mei；划切小满待取 → 筛选保持、空状态与撤销同样通过；`window.__KD__.state.filter` 全程未变。
- **空状态自然文案**：人员存在但当前页签为空 → 「小满没有待取件」；人员各状态均无件 → 「{name}还没有快递 / 名下的快递到站后，会出现在这里。」且无跳转按钮（逻辑分支已核对，mock 中两位人员均有包裹，未触发零包裹分支）。空状态跳转后焦点落在激活页签。
- **详情底部**：390×844 待取面板 Hp=409.58px、已取 407.58px；两者 `is-scroll=false`、detailScroll == client、最后控件到面板底边 20.00px；375/360/320 的 gap 为 19.16/18.31/16.09px；横屏 844×390 `is-scroll=true`、内部可滚、关闭按钮可点；待取与已取面板截图均无「更新时间」下方大块空白。
- **立即点击竞态**：筛选切换后下一帧直接点首卡，t=0 面板 hero 与卡片矩形完全对齐（`left/top` 16/250.578、宽 358、高 165.77 vs 165.72）；转场属性仍仅 `transform` ×3 + `opacity` ×3 + `clip-path` ×1；本版一次展开+收起 `Layouts +6`、`RecalcStyle +60`、`ScriptDuration ≈ 7ms`；收起末帧与初始列表逐像素 diff=0；中途反向缩放连续（1.0507 → 1.0397 → 1.0525 → 1.0742 → 1.0887）无跳变。
- **响应式**：375×812 / 360×780 / 320×568 / 1280×900 / 844×390 全部 `scrollWidth == innerWidth`（桌面滚动条除外，无横向溢出），人员条三等分不被挤压；320 宽下人员名称与计数仍在一行内。

### 8.2 第三轮追加验证（配色/平台色/缓存持久化，Chromium 151 390×844）

- **配色与平台色**：`meta theme-color=#f2ede6`；首屏 3 张卡片/详情徽标为「菜鸟驿站」蓝 `rgb(43,74,136)` on `#e9eef9`、「丰巢柜」梅子紫 `rgb(120,62,94)` on `#f4e9f0`；图标方底 `#31569f` / `#88496e`；白字/浅底文字/胶囊对比度均按 §0.4 表达标（实际计算值）。
- **缓存读取与不闪空**：首次加载后 `localStorage` 含 `kd.cache.v2`（schemaVersion 2, savedAt, syncedAt, loginState, parcels），首帧直接渲染 3 张卡片（无 list-enter 淡入），无空列表帧；500ms 后 `runSync('auto')` 成功回写 `syncedAt`，无重绘。
- **UI 状态持久化**：切到 `已取件` + `全部` 并滚动到 `scrollY=260`（页面高度 1375）→ 刷新：`tab=picked`、`filter=all`、`data-active=all`、`scrollY=260`、列表 6 张（p4…p9）全部恢复；`kd.ui.v1` 轮询写入 `tab/filter/scrollY`。
- **标记持久化**：待取全部下详情标记 p1 → 立即 `p1=picked`、缓存 `p1=picked`、列表剩 p2/p3、页签计数 2/7、人员计数 2/1/1、Toast「已移入已取件」；刷新后仍 `pending/all`、p1=picked、列表 p2/p3、计数一致；1.1s 后后台同步未回退。
- **乐观回滚**：`failNextMark()` 后标记 p2 → 乐观帧（540ms 检查）p2=picked、列表仅 p3、人员计数 1/1/0、Toast 正常；再约 420ms 后回滚为 `pending`，卡片 p2/p3 恢复、计数 2/1/1、页签 2/7、缓存 p2=pending、Toast「标记失败，已恢复到待取件」。
- **登录过期 + last-good**：`simulateLoginExpired()` → `#syncBanner` 显示「当前为上次同步数据 · 登录已过期，请重新扫码」，缓存 loginState=expired，列表仍为 p2/p3；刷新后 banner 仍在、列表仍为 p2/p3、登录态 expired；点刷新 → Toast「登录已过期，请重新扫码」，banner 与数据不变；`restoreLogin()` → banner 隐藏、loginState=valid。
- **手动刷新冷却 / 同步失败**：恢复后点刷新 → 等待 520ms 后 Toast「已是最新」；立即再点 → Toast「刚刚已更新」（未发起新请求）；`simulateSyncFailure()` 后 `syncNow('manual')` 返回 `NETWORK`，列表仍 p2/p3、p1 仍 picked，缓存未丢。
- **回归**：核心转场只动 `transform`/`opacity`/`clip-path`；首卡在 390×844 下 `top=250.578`，t=0 hero 与卡片对齐（宽高误差 0.05px）；关闭末帧列表逐像素一致；详情待取/已取底部 gap=20.00px；无 console/pageerror。

---

## 9. 真机验收清单（iPhone Safari）

- [ ] 打开面板：至少 60fps 主观流畅；无白屏帧、无重影、无顶部/底部元素错位。
- [ ] 观察面板 hero 的取件码、站名、徽标、色条：任一帧只有一份；色条紧贴面板左边缘与顶部圆角。
- [ ] 在展开中途立即点遮罩/关闭/Esc：从当前位置续飞，不跳；回程不出现最后一秒空白。
- [ ] 待取件与已取件各打开一次：面板形态与手感一致；已取件无物流轨迹。
- [ ] 账号色条颜色与头像一致；取件码/单号点按复制、按钮复制均有 Toast。
- [ ] 划切（横向、斜向、快速纵向）标记已取 + 刀光 + 彩带；慢速上下拖动仍可正常滚动列表。
- [ ] 配色/平台标识：整体暖灰更克制、无渐变；菜鸟驿站（靛蓝徽标）与丰巢柜（梅子紫徽标）在卡片与详情一眼可辨，且不与账号色/状态色混淆。
- [ ] 启动/刷新：有缓存时首帧直接出上次数据（无空列表、无淡入白屏、无跳版）；滚动位置/页签/人员筛选恢复；约 0.5s 后静默同步不打断界面。
- [ ] 标记已取件：先即时更新并写缓存；撤销/失败回滚计数、列表、缓存、Toast 正确；刷新后仍保留已取状态。
- [ ] 登录过期（模拟）：不清空列表，顶部出现「当前为上次同步数据 · 登录已过期，请重新扫码」，刷新后仍在；重新登录后消失。
- [ ] 手动刷新 30s 冷却与单飞；网络失败保留缓存并提示「网络不太稳定，请稍后再试」。
- [ ] 人员筛选（全部/小明/小满）：滑块随点击顺滑移动（280ms）；三个计数与当前页签一致、菜鸟+丰巢合并；切页签/划切/标记/撤销后人员筛选保持；320/360/375/390 不溢出不换行。
- [ ] 某人员无待取/无已取/零包裹时显示自然空状态文案；「查看已取件/查看待取件」保留人员筛选。
- [ ] 详情面板底部：更新时间/取件时间下方只有复制按钮 + 标记/已取件状态行 + 约 20px 底部内边距；无大块空白；横屏内容超出时可滚动。
- [ ] 筛选/页签切换后立刻点卡片：浮层仍从卡片矩形原点起飞，无错位、无重影。
- [ ] 设置 → 辅助功能 → 减弱动态效果：打开/关闭瞬时、无彩带；减弱透明度下无模糊仍可读。
- [ ] 屏幕旋转/改变窗口宽度：浮层不残留；卡片与面板宽高比保持 358:326。
- [ ] VoiceOver：卡片读出一句完整信息；弹层标题/关闭按钮/复制按钮可读；关闭后焦点回到原卡片。
