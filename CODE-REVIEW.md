# CODE-REVIEW · 快递（kuai-di-2）单文件原型与 Space 优化清单

审查对象：`/home/user/muse/kuai-di-ui/index.html`（单文件原型，含内联 CSS/JS 与 vendored NumberFlow 0.6.2、canvas-confetti 1.9.4）。
审查范围：帧率与重绘、粒子/监听器/定时器清理、手势冲突、状态一致性、无障碍与降级、开源组件使用；以及基于 `kuai-di-login/README.md` 已知架构的 Space 优化清单（Space 源码不可得，相关条目为可落地建议，需按实际代码核对）。

> 本文件不包含任何真实取件码、单号、手机号或 cookie；所有示例值均为原型 mock 虚构值。

> ⚠ **最新增量（第七轮）审查以 §2F 为准**：真机切卡重影/歪斜/刀光错位修复（内层 clip + 外层 2D transform 分层、固定切线一次性 clip、净位移进度、小幅张开/旋转、刀光贴切线）；其余以 §2E（Toast 22px、手势阈值、手指进程切卡、同步自动庆祝）、§2D、§2C 为准。
>
> ⚠ **第四轮审查与规格以 §2C 为准**：蓝白配色 + 四类地点色、Floating UI 人员下拉（动态账号，不再写死小明/小满）、取件码回归修复、缓存 v3。§2A/§2B 中的人员分段条/暖灰配色/缓存 v2 为历史记录。

---

## 0. 结论摘要

本版在原型中**直接优化并验证**的问题：

1. **展开中途白色空板**：取消详情正文 96ms 延迟淡入，改为由 `clip-path` 裁切自然揭示，展开 t=90ms 时已能看到地址/营业时间，不再出现「只有 hero 的白色大板」。
2. **中途露出的阴影板**：`morphShadow` 增加 `scaleY(f0 → 1)`，与裁切后的可见高度同步；修复了 t=90/180ms 面板下方多出一截灰色阴影的问题。
3. **色条贴边**：面板色条改为 `.panel` 直接子元素（`left:0; top:0; bottom:0`），任何一帧与左边缘严丝合缝并贯穿面板全高；不再止于 hero 底部或与面板边缘产生缝隙。
4. **首帧与列表对齐**：hero 使用 `cqw` 单位 + 常数缩放比 `s0 = 358/326`，t=0 时面板 hero 与卡片矩形误差 0.05px（cqw 取整），无重影、无卡片闪现。
5. **缓动与反向**：缓动改为更平顺的 `cubic-bezier(0.4, 0.4, 0.2, 1)`；中途反向读取当前 `morph` 缩放进度，按比例缩短回程（170–360ms），CSS Transition 从当前值续飞；实测缩放序列连续无跳变。
6. **首帧/末帧空白**：`finishClose()` 在同一个同步任务内隐藏浮层、解锁、恢复源卡片或执行 `afterClose` 重绘；收起末帧仍是卡片形态，不会出现最后一秒空白。
7. **手势竞争**：触屏用 `touchstart/touchmove` 非被动监听实现「横向/斜向立刻切，纵向慢拖让给滚动，纵向快甩才切」，鼠标/触控笔走 Pointer Events；手势结束抑制幽灵 click；`cutSet` 期间禁止打开新详情，避免离场动画与列表重绘/浮层关闭竞争。
8. **无障碍**：卡片后 `.is-source` 隐藏 + `inert` + `aria-hidden` + 焦点陷阱 + 焦点归还；详情内取件码/单号支持 Tab 聚焦后 Enter/Space 复制；关闭按钮/图标按钮/空状态按钮/Toast 动作触控热区补齐到 44px；三级文字色 `--ink-3` 为 `#726960`（对背景 4.62:1，满足 WCAG AA）。
9. **开源组件落地**（响应 `USER-NOTE.md`）：数字滚动用 NumberFlow（MIT，15.8KB min / 5.2KB gzip），礼炮用 canvas-confetti（ISC，24.9KB / 6.9KB gzip），两库均内联并保留完整许可证；仅在页签计数、礼炮两处使用，不干扰共享元素面板。
10. **降级**：`prefers-reduced-motion` 打开/关闭瞬时、<br>无刀光/礼炮/离场；`prefers-reduced-transparency` 去模糊；NumberFlow 在缺少 CSS `round()` 的浏览器降级为纯文字；剪贴板失败有 `execCommand` 兜底。
11. **构建清洁度**：无外部请求、无字体/图片请求、无 console 报错；`resize` 仅宽度变化时重算并重绘列表，iOS 地址栏导致的高度变化不重绘。

仍需真机或 Space 侧配合的事项见 §4/§5。

---

## 1. 本版实现审查（按主题）

### 1.1 性能：帧率、重绘、合成层、粒子

#### 已落地优化

| # | 优化 | 实现位置 | 效果 / 取舍 |
|---|---|---|---|
| 1 | 逐帧只改 `transform` / `opacity`，加一条单层 `clip-path` | `openDetail`、`closeDetail` 的 inline transition 设置 | 彻底避免逐帧 `width/height/top/left/border-radius` 布局；`document.getAnimations()` 中过渡属性只有 `transform`、`clip-path`、`opacity`。**取舍：** `clip-path` 不是布局属性，但仍是遮罩/绘制操作，Safari 上是否完全走合成器需真机 Timelines 验证；当前作用在单个面板层、每帧仅一个 `inset()` 插值，且没有子元素同时动画，风险可控。 |
| 2 | 圆角用 `clip-path: inset(... round ...)` + 缩放补偿 | CSS `.clip`、`openDetail` 的 `r0 = 22 / s0`、`r1 = 32 * Wp / 326` | 不逐帧写 `border-radius`；起始圆角视觉上精确等于卡片 22px，结束为 32px。取舍：`clip-path` 半径随 scale 变化，是「缩放补偿圆角」，与直接改 `border-radius` 的观感一致且不触发布局。 |
| 3 | 阴影层同步裁切高度 | `.morph-shadow { transform-origin: 0 0 }` + JS `scaleY(f0 → 1)` | 修复中途阴影板外露；只多一个 opacity/transform 层。`box-shadow` 本身静止不重绘，仅改其 `opacity/transform`。 |
| 4 | 取消正文延迟淡入/位移动画 | `detailHTML`/CSS `.detail` | 修复展开中途白板；减少一层 `opacity+transform` 动画和两个过渡属性。正文由裁切自然露出，关闭时随裁切收回，无幽灵内容。 |
| 5 | 主元素唯一来源 | `heroHTML()`；源卡片 `.is-source { visibility: hidden }` | 零克隆、零 VT 快照、零重复文字层；没有「隐藏克隆继承状态导致空白」的可能。 |
| 6 | `will-change` 克制 | CSS：仅 `.seg-thumb`、`.scrim`、`.morph`、`.morph-shadow`、`.clip`、`.close-btn` 6 处 | 列表卡片不常驻 `will-change`；`.overlay[hidden] { display:none }` 时浮层相关合成层消失；不会因 9 张卡片各建大层而挤爆 GPU 内存。 |
| 7 | 模糊层静态化 | `.scrim { backdrop-filter: blur(9px) saturate(1.04); opacity }` | 不逐帧改 `blur()` 半径（那会逐帧重采样背景）；只让静态模糊层淡入淡出。9px 半径较克制；`prefers-reduced-transparency` 与不支持时自动退化为纯压暗。 |
| 8 | 刀光 Canvas 轻量化 | `fxResize`、`fxFrame`、`addTrailPoint` | DPR 上限 2；最多保留 64 个轨迹点；TTL 170ms；无轨迹/粒子时立即停 rAF 并清空画布；只有一个 `save/restore` 与少量路径描边；无粒子循环。 |
| 9 | 礼炮使用 canvas-confetti 独立画布 | `fireConfetti` + vendored 脚本 | 54 片（24+15+15）远低于库的常规负载上限；库自管 Canvas/物理/清理；与 `#fx` 刀光 Canvas 分离，避免相互 `clearRect`。默认 `useWorker: false`（避免 file:// / CSP 兼容问题）。 |
| 10 | 数字滚动只用于计数 | `setNumberFlow`、`renderMeta` | 缓存上次值，只在值变化时 `update()`；第二轮扩到 2 个页签计数 + 3 个人员筛选计数，切换/标记/撤销最多 4–5 个 1–2 位数字同时滚动，成本仍可忽略；不会在列表重绘时无意义重播。 |
| 11 | resize 去抖与按需重绘 | `resize` 监听：rAF 合并；仅宽度变化时 `applySizes() + renderAll()`；高度变化关闭浮层但不重绘列表 | 修复 iOS 地址栏隐藏/显示引发的高度 resize 导致整表重绘的问题；宽度变化（旋转/窗口拉伸）仍正确重算。 |
| 12 | 打开测量集中、动画期间零布局读取 | `openDetail`：锁滚动 → 读卡片矩形 → 测自然高度 → 写初始帧 → 一次强制回流 → 写终点 | 只有打开前一次测量；动画期间 JS 不参与逐帧样式写入；中途反向仅在点击关闭时读一次 `getComputedStyle`。 |
| 13 | `resetOverlay` 清理 | `finishClose` → `resetOverlay` | 清空 `panel.innerHTML`、内联样式与 transition、圆角、定位；关闭后不保留大 DOM/内联过渡；下一次打开重新构建。 |

#### 实测记录（headless Chromium 151，390×844，DPR 2，无 GPU）

| 指标 | 结果 |
|---|---|
| 一次完整展开 + 收起时长 | 约 941ms（rAF 采样） |
| 帧数 / 平均帧间隔 | 57 帧 / 16.51ms（中位 16.7ms，p95 16.8ms，最大 33.3ms，仅 1 帧 >20ms） |
| 期间 `LayoutCount` 增量 | +6（打开测量、锁滚动、关闭收尾等一次性布局） |
| `ScriptDuration` / `LayoutDuration` / `RecalcStyleDuration` | 约 9ms / 6ms / 17ms |
| 过渡属性 | `transform` ×3、`opacity` ×3、`clip-path` ×1（7 个 CSSTransition） |
| 查看器报错 | 0 |

> 说明：headless + `--disable-gpu` 的 60fps 抽样只能证明「没有逐帧布局/脚本阻塞」，**不能替代 iPhone 真机 120Hz ProMotion 与低端机测试**。真机重点观察 `backdrop-filter` 与 `clip-path` 在 WebKit 的合成表现；若低端机出现掉帧，优先把遮罩模糊降到 6px 或改为纯压暗（保留 transform/clip 几何），而不是把 `clip-path` 换回 `width/height`。

#### 剩余性能风险与建议

- **Safari 合成器差异**：`clip-path` 动画在 WebKit 上可能走重绘/遮罩而非纯合成；当前只有一个面板在动，预期可接受。Space 集成后若使用 React 严格模式，确保不要因父级重渲染反复重建 overlay DOM。
- **`backdrop-filter` 低端机**：9px 模糊 + saturate 在旧机型可能掉帧；可对低端机通过 `prefers-reduced-transparency` 或能力探测降级为纯 `rgba` 遮罩。
- **长列表**：原型为 9 条 mock，全量重渲染无压力；Space 真实数据若超过 50–100 条，列表应使用虚拟滚动或 `React.memo` + 稳定 key，避免切换筛选时全量布局。
- **canvas-confetti 首次加载**：首次划切时才创建 Canvas 与 54 片粒子，无预热；如需进一步减负，可在首次打开卡片后空闲时 `requestIdleCallback` 预热库实例。
- **vendored 体积**：两个库占单文件约 41KB（gzip 约 12KB）；Space React 应改用 npm 按需打包（`@number-flow/react` / `number-flow`、`canvas-confetti`），不要继续内联 vendored 副本。

### 1.2 粒子、监听器、定时器与内存清理

| 资源 | 管理方式 | 审查结果 |
|---|---|---|
| 刀光 rAF | `fxEnsure()` 按需启动；`fxFrame` 在 `trail` 为空时自动停并清空 | 空闲零 rAF；指针移动时 `addTrailPoint` 重启。无 particle 数组残留。 |
| 刀光 Canvas | `fxResize()` 仅在初始化与 resize rAF 内重设尺寸；DPR ≤ 2；`remove` 不适用（固定画布） | resize 后重新设置 transform；页面销毁时无未取消 rAF（trail 空后已停）。 |
| 礼炮 Canvas | canvas-confetti 自建、复用、空闲自动隐藏/清理 | 库内部管理；`disableForReducedMotion: true`；`zIndex: 70`，低于 Toast 80。 |
| `openTimer` | `openDetail` 设置，`closeDetail` / `finishClose` / `resetOverlay` 清理 | 不会在关闭后把 phase 改回 open。 |
| `closeTimer` | `closeDetail` 设置，`finishClose` / `resetOverlay` 清理 | 即使 transition 提前完成，最迟 `dur+45ms` 收尾；关闭中再次触发被 phase 拦截。 |
| `toastTimer` | `showToast` 重新计时；`hideToast` / 展示新动作 / `openDetail` 清理 | `toastActionCb` 随之清空；隐藏时按钮 `hidden=true` 不再可聚焦。 |
| 切水果提交 `setTimeout(175ms)` | 单次短定时；`cutSet` 防重复；`commitMark` 幂等 | 极端情况下页面关闭时定时器随页面销毁；在 React 移植时仍建议纳入 effect cleanup。 |
| 切闪 `setTimeout(280ms)` | 回调检查 `flash.isConnected` 后移除 | 若卡片提前被重渲染移除，不会报错。 |
| 事件监听 | 全部在 IIFE 初始化时注册一次：tabs / filters / refresh / list / panel / scrim / closeBtn / toastAction / document keydown / window pointermove+up+cancel / resize / reduceMotionQuery change / touchstart+move+end+cancel（list）/ touchmove（overlay） | 无每次打开/关闭重复注册；**唯一常驻非被动监听**是 list 的 `touchmove`（只做手势认领，未认领直接返回）与 overlay 的 `touchmove`（打开时才实际工作）。 |
| 窗口 pointer 监听 | `pointermove/pointerup/pointercancel` 常驻，无 gesture 时第一行即返回 | 鼠标悬浮/点击页面开销可忽略。 |
| 调试句柄 | `window.__KD__` 暴露 state/open/close/geometry | 原型测试用；生产 Space 删除或只在 DEV 暴露。 |
| 内存 | `resetOverlay()` 清空 `panel.innerHTML` 与内联样式；`flowValues` 用 `WeakMap` | 无 DOM 节点缓存泄漏；NumberFlow 节点常驻（仅 2 个）。 |

### 1.3 手势冲突：切水果 vs 滚动 vs 点击

#### 仲裁规则（与 `updateGesture` / `finishGesture` 一致）

| 输入 | 认领条件 | 后续行为 |
|---|---|---|
| 触屏横向 / 斜向拖动 | `|dx| > 0.82 × |dy|` 且 `|dx| >= 12px`（任意速度） | 立即认领；`touchmove` 调 `preventDefault()` 防滚动；绘刀光；`SLASH_MIN = 56px` 才切 |
| 触屏纵向慢拖 | 不认领 | 浏览器正常滚动；浏览器发 `touchcancel` 后 `finishGesture(cancelled=true)` 清状态，不改数据 |
| 触屏纵向快甩 | `dist >= 20px`、`elapsed <= 220ms`、`dist/elapsed >= 0.8 px/ms` | 在首个满足条件的 `touchmove` 立即认领并 `preventDefault()`，任何方向（含向下/向上）可切 |
| 鼠标 / 触控笔 | 任意方向 `dist >= 12px` | Pointer Events + `setPointerCapture`；拖出卡片仍跟踪；`SLASH_MIN = 56px` 才切 |
| 点击卡片（触屏/鼠标） | 未认领、位移 ≤ 8px、未被抑制 | 原生 `click` 打开详情 |
| 划切后的幽灵 click | gesture 认领后设置 `suppressClickUntil = now + 420ms`；未达 56px 的拖动设 320ms | 抑制一次误触打开；**新的 `pointerdown`/`touchstart` 会立即清零**，不会误伤下一次正常点击 |
| 划切离场 175ms 内 | `state.cutSet.size > 0` | 禁止新手势和点击打开，避免「详情打开的同时列表被离场定时器重绘」导致源卡片被替换、关闭落点错位 |
| 浮层打开时 | 背景滚动锁定（`html/body.is-locked` + 非滚动区 `touchmove.preventDefault`）；详情内容仅在 `Hp` 被夹小、`.detail` 可滚时允许滚动 | 背景不跟滚；滚动位置在关闭后恢复 |

#### 已修复的冲突/边界问题

- **纵向划切与滚动的矛盾**：完全禁止纵向切会违背「任意方向划切」；完全放行纵向会抢滚动。现在采用「慢拖让滚动、快速甩动才认领」的速度闸门；触屏用 `touchstart/touchmove` 专线（非被动 `touchmove`）而非 Pointer Events，避免 Pointer/Touch 双通道重复累计 `dist`；鼠标/触控笔仍走 Pointer Events。
- **点击误触**：划切/移动后的 click 被时间窗抑制；触屏 `touchstart` 不调用 `preventDefault`，所以正常轻点仍能合成 click 打开卡片。
- **`cutSet` 竞态**：一次只能有一个离场中的划切；切水果动画 175ms 完成标记并重绘后，才允许下一次划切或打开详情。
- **滚动锁定恢复**：实测 `scrollY=220` 打开详情仍为 220，关闭后仍为 220（`scrollTo` 仅在偏差 >1px 时纠正）。
- **浮层内部滚动**：横屏 844×390 时面板高度被夹到 316px，`.detail` 可滚动 92px；遮罩/面板空白区拖拽不会带动背景。

#### 已知取舍与残余风险

- **快速纵向甩动可能被判定为划切**：这是「任意方向划切」与「纵向滚动」之间的固有取舍；当前阈值 0.8 px/ms + 220ms 偏快，普通上下滑不受影响。如果用户反馈误切，可把纵向认领阈值提高到 1.0–1.2 px/ms，或长按 120ms 后再允许纵向认领（原型未加长按，避免增加操作步骤）。
- **多指触控**：第二个手指按下时 `e.touches.length !== 1` 直接忽略，不影响已有手势；如果用户同时双指缩放，浏览器通常会发 `touchcancel` 清理。
- **触屏 Safari 的非被动 `touchmove`**：监听器挂在列表容器上，只有手势进行中且认领后才调用 `preventDefault`；正常滚动路径只有一次早期返回，实测可滚动。若真机上滚动起手发涩，可将 `touchmove` 改为只在 `touchstart` 后动态挂载、`touchend/touchcancel` 卸载。
- **鼠标拖拽**：鼠标在卡片上拖动 12px 即认领，即使很慢；这是桌面端「拖即切」的预期；短于 56px 松手会取消并抑制 click 320ms，不会误开详情。

### 1.4 状态一致性（待取 / 已取 / 筛选 / 去重）

#### 设计

- 唯一数据源：`let parcels = buildMockParcels()`；所有列表、计数、摘要、空状态、面板内容都由它派生。
- 派生函数：`filteredItems(tab, filter)` 每次按 `{status, account}` 过滤并排序（待取按 `updatedAt` 倒序，已取按 `pickedAt` 倒序）；不缓存派生态，避免状态不同步。
- 状态流转：`pending → picked` 只经 `commitMark(id)`；内部校验 `p.status === 'pending'`，写入 `pickedAt = updatedAt = Date.now()`，保存 `prev` 快照用于撤销；`picked → pending` 只经 Toast 的撤销回调，校验 `q.status === 'picked'` 后恢复原 `pickedAt/updatedAt`，排序位置也恢复。
- 「详情里标记已取」：先 `closeDetail({ afterClose })` 播完 360ms 镜像收起动画，`finishClose` 隐藏浮层/解锁后执行 `commitMark(p.id)`，再放礼炮/焦点回到当前页签——**不会在关闭动画中把源卡片抽走**。
- `activeId` 只在打开时设置、`finishClose` 清空；`cutSet` 用 Set 保证同一包裹不重复切、不并发切。
- 点击遮罩/Esc/关闭按钮统一走 `closeDetail`；`closing` 期间重复调用被忽略；`resize`（宽度变化或高度变化 >120px）触发 `finishClose()` 立即收尾并清理状态；`prefers-reduced-motion` 变化时若浮层开着也会立即收尾。
- 浮层打开时：`app.inert` + `aria-hidden`，页签/筛选/刷新/列表 handler 里也有 `state.phase !== 'closed'` 守卫双重保险。

#### 边界用例核对

| 场景 | 行为 |
|---|---|
| 筛选「小满」+ 待取仅 1 件 → 划切/标记已取 | 待取 0、已取 4（筛选计数）、摘要更新、空状态显示「小满没有待取件」+「查看已取件」；NumberFlow 滚到 0 / 4 |
| 空状态点「查看已取件」 | `data-goto-tab` 委托切到已取页签，保留当前账号筛选 |
| 已取页签双击/重复点标记 | 已取详情没有「标记为已取件」按钮，只有「已取件」静态状态行；不会二次入库 |
| 撤销后再次撤销 | Toast 已被新提示替换/无动作按钮，旧回调清空；不会重复恢复 |
| 切水果动画途中切换页签 | 离场定时器按 `id` 提交 `commitMark`，随后按当前 tab/filter 重绘；不会把卡片插回错误页签 |
| 切水果途中打开另一张卡片 | 被 `cutSet` 阻止 175ms；离场结束重绘后才允许打开，避免面板源卡片被替换 |
| 打开详情时屏幕旋转/宽度变化 | `finishClose()` 立即清理浮层并恢复列表；`applySizes()` 按新宽重算，不残留 overlay 或锁滚动 |
| 剪贴板失败 | `copyText` 先尝试 `navigator.clipboard`，失败/不可用回退 `execCommand('copy')`，再失败 Toast「复制失败，请长按选择文本」 |
| 空取件码（真实已签收无历史码时） | 显示 `—`，复制回退提示「暂无取件码」，不伪造数据 |

#### 残余风险

- 原型每次刷新恢复 mock 初始数据；持久化与服务器同步由 Space 负责。
- 面板打开期间若后台数据刷新，原型不会实时更新已打开面板（快照语义；对转场稳定性更安全）。Space 集成时建议：**面板打开期间冻结该 parcel 的快照，关闭后再更新**，避免 hero 内容在转场中途变化导致落点卡片文字不一致。
- 列表重绘是整表 `innerHTML` 替换（9 条 mock 足够）；Space 真实列表应使用稳定 key、memo，并避免整表重建导致划切/焦点丢失。

### 1.5 无障碍、对比度与降级

| 项目 | 实现 / 修正 | 验证 |
|---|---|---|
| 语义结构 | `role=tablist/tab/tabpanel`、`aria-selected`、roving `tabindex`、方向键/Home/End；筛选 `aria-pressed`；列表卡片 `role=button tabindex=0` + 完整 `aria-label`（账号/品牌/驿站/取件码/快递+单号/状态）；关闭按钮 `aria-label="关闭详情"` | Playwright 键盘测试通过 |
| 弹层语义 | `role=dialog aria-modal=true aria-labelledby=panelStation`（id 全页唯一，仅面板 hero 输出）；`#app` 加 `inert` + `aria-hidden` | 无重复 id；焦点不会进入后台 |
| 焦点管理 | 打开后焦点到关闭按钮；Tab 顺序：关闭 → 取件码 → 单号 → 复制取件码 → 复制单号 → 标记为已取件 → 循环；Shift+Tab 反向循环；Esc 关闭；关闭后焦点回原卡片（重绘场景回当前页签） | 实测顺序与焦点归还通过 |
| 键盘复制（已补优化） | 面板内取件码/单号 `role=button tabindex=0 aria-label="复制取件码 …"`；Enter/Space 触发复制；列表卡片内不加可聚焦子元素，避免嵌套按钮 | 实测 Enter/Space 均复制成功并 Toast |
| 对比度（已补优化） | 最终色板：主文字 15.0:1、次要 `#655d55` 5.55:1、三级 `--ink-3 #726960` 4.62:1；状态/品牌胶囊文字 5.31–7.41:1；焦点描边 `#b4532f` 对背景 4.27:1（非文本 3:1 达标） | 计算值见 `INTEGRATION.md` §3 / §0.4 |
| 触控热区（已补优化） | `.icon-btn` 42→44px；`.empty-btn` 40→44px；`.close-btn` 视觉 36px + `::after` 扩为 44px；第二轮 `.person-btn` 视觉 40px + `::after inset:-2px 0` 扩到 44px 高（旧 `.chip` 已移除）；`.btn` / `.btn-mark` / `.picked-stamp` / `.toast-action` ≥44px | CSS 核对 + 实测按钮 118×40、热区 44 |
| 动效降级 | `prefers-reduced-motion: reduce`：JS 打开/关闭瞬时、无刀光、无彩带、无离场动画、无卡片进入动画；CSS 全局把 animation/transition 压到 0.01ms；NumberFlow 自身遵循设置 | 实测 reduce 下 phase 立即 open，面板直接终态 |
| 透明降级 | `prefers-reduced-transparency: reduce`：scrim/closeBtn/toast 去 `backdrop-filter`，scrim 改用 0.54 实色； | CSS 规则已核对 |
| 旧浏览器 | 无 `container-type` 时 hero/panel `--u: 1px` 回退；无 CSS `round()` 时 NumberFlow 不初始化、计数用纯文字；`execCommand` 复制兜底；`inert` 不支持时仍有 aria-hidden + 焦点陷阱 | 逻辑分支核对 |
| 动效文案/状态 | Toast `role=status aria-live=polite`；操作按钮隐藏时 `hidden` 不可聚焦；取消/撤销语义清晰 | — |

**未覆盖 / 已知限制：**

- 未在 VoiceOver 下实际听测（自动化只验证 DOM 语义、焦点顺序和键盘操作）；Space 发布前建议真机 VoiceOver 走查。
- 无深色模式：本版依据「明亮温暖」需求只做浅色；如需深色，按现有 CSS 变量成对补 `prefers-color-scheme: dark` 即可，转场几何无需改动。
- 关闭按钮 36px 视觉直径，小于 iOS 44px 视觉建议，但热区已通过 `::after` 扩到 44×44；如设计允许可直接把视觉改为 40px。
- 复制取件码/单号的 Toast 内容包含「取件码已复制 / 单号已复制」，不播报具体值；对屏幕阅读器更安全。

### 1.6 开源组件使用审查

| 组件 | 使用位置 | 体积 | 审查意见 |
|---|---|---|---|
| NumberFlow 0.6.2 + esm-env 1.2.2（MIT） | 页签 `countPending` / `countPicked` | 15.8KB min / 5.2KB gzip | 仅用于数字计数，不用于取件码（取件码含字母、连字符，且必须作为共享元素静态连续，不能滚轮换字）。`setNumberFlow` 做值缓存；首渲染不重播；能力不足回退纯文字。Shadow DOM 内部使用 CSS mask/gradient；2 个 1–2 位数字开销可忽略。许可证与 esm-env 声明已内联。 |
| canvas-confetti 1.9.4（ISC） | `fireConfetti`（划切成功、详情标记已取） | 24.9KB min / 6.9KB gzip | 独立 Canvas，`zIndex: 70`；Toast 80 不被遮挡；`ticks: 170` 约 2.8s 后自动清空；`disableForReducedMotion: true` 双保险；未启用 Worker 以兼容 file:// 与严格 CSP；无自定义粒子需要清理。许可证已内联。 |
| 自研 Toast / 刀光 / 手势 / 转场 | 原型 | 约 12KB 应用 JS（含列表/渲染/手势） | 选择理由与替代方案评估见 `INTEGRATION.md` §2；Space React 集成时 Toast 换 Sonner、数字换 NumberFlow React 包、礼炮继续 canvas-confetti。 |

---

## 2. 本版已直接写入原型的优化清单（交付核对）

- [x] 单元素持久化 FLIP，零克隆、零 View Transitions 伪元素；t=0 主元素与卡片对齐。
- [x] 仅 `transform` / `opacity` / `clip-path` 过渡；无逐帧布局属性。
- [x] 圆角通过 `clip-path: inset(... round ...)` + 缩放补偿；色条贴面板左边缘且贯穿全高。
- [x] 修正展开中途白色空板（正文不再延迟淡入）。
- [x] 修正展开/收起中途阴影板外露（阴影 `scaleY(f0→1)`）。
- [x] 柔和减速曲线（`cubic-bezier(0.4, 0.4, 0.2, 1)`）；360ms；完整反向镜像；中途反向按进度续飞（170–360ms）。
- [x] `finishClose` 同帧收尾，无最后一秒空白；源卡片与浮层不同时可见。
- [x] 垂直线条/横向/斜向/鼠标任意方向划切；慢速纵向拖动只滚动；幽灵 click 抑制；`cutSet` 防竞态。
- [x] 切水果刀光 + canvas-confetti 礼炮彩带；减弱动态下全部跳过。
- [x] 页签数字使用 NumberFlow；待取/已取同组件同逻辑；无物流轨迹。
- [x] 人员筛选（全部/小明/小满）为全宽滑块分段：账号色、当前页签计数、待取数/已取数联动、筛选保持、空状态、摘要/页签/列表计数一致。
- [x] 取件码/单号点按复制 + 按钮复制 + 键盘复制 + 失败兜底 + Toast。
- [x] 44px 触控热区补齐；三级文字对比度修正；键盘焦点陷阱/恢复/Esc。
- [x] `resize` 按需重绘（仅宽度变化）；单次测量，动画期间零布局读取。
- [x] 首屏与过渡 DOM 清理；无外部请求；许可证合规（含 esm-env）。
- [x] 去除重复的 `setOverlayTransitionsNone` 调用、cutSet 期间打开守卫、点击抑制重置时机修正。
- [x] 回归通过：功能脚本、冻结帧、中途反向采样、触屏 CDP、键盘/无障碍、375/360/430/1280/横屏、reduced-motion、滚动位置保持。

---

## 2A. 第二轮复查增补（人员筛选 / 详情底部留白 / 切换竞态）

> 第二轮成品体积：`index.html` 约 126 KB（gzip 约 35 KB），增加约 4 KB 主要是人员筛选条 CSS/JS 与文档注释；vendored 库未变。

> 对应本轮用户反馈「人员筛选按钮 + 醒目 + 各自待取件数 + 页签联动 + 滑动 + 筛选保持 + 空状态」与「详情面板更新时间下方大块空白」。本轮没有改动单元素 FLIP、360ms、缓动、阴影/色条/手势阈值。

### 2A.1 人员筛选：结构、交互、状态、无障碍

| 维度 | 实现 / 审查结论 |
|---|---|
| 视觉与可见性 | 旧独立胶囊（36px、无计数）换为全宽三等分胶囊分段（`.people` 44px 高、白底 62% + 0.5px 描边）；滑块 `.people-thumb` 用账号色：全部 `#1d1915` / 小明 `#a84f2d` / 小满 `#20695b`；激活文字/圆点白，计数胶囊 `rgba(0,0,0,.20)`；最终配色对比度：白字 5.50（小明）/ 6.50（小满）/ 17.47（全部）；非激活文字 6.46（对白）；圆点（非文本）4.30 / 4.98。旧 `.filters/.chip/.chip-dot` 样式已删除，无死 CSS 残留。 |
| 动效与性能 | 滑块位移只用 `transform: translate3d(0/100%/200%,0,0)`，280ms `var(--ease)`；换人时底色 `background-color 220ms ease`（仅一个 118×40 小层，不逐帧布局）；`will-change: transform` 只加在滑块（新增 1 个合成层）；列表淡入 `listIn` 改为 **仅 opacity 220ms**（去掉 translateY + opacity 双属性）；页签滑块 280ms 不变；计数 NumberFlow 只滚 5 个 1–2 位数字。属性/布局复查：无 width/height/top/left 动画。 |
| 计数语义 | `facetCounts(state.tab)` 单次遍历 `parcels`，按账号合并菜鸟 + 丰巢：待取页签下即各自待取件数（全部 3 / 小明 2 / 小满 1）；已取页签下为各自已取件数（6 / 3 / 3），与页签计数（筛选后）一致；`aria-label` 同步为「全部/小明/小满，待取 N 件 / 已取 N 件」。若要固定只显示待取数，只需把 `facetCounts(state.tab)` 改成 `facetCounts('pending')`（一行，但已取页签下人员计数会与列表件数不一致，不建议）。 |
| 筛选状态 | `state.filter ∈ {all,fu,mei}` 与 `state.tab` 正交，只由人员按钮点击修改；切页签、筛选、划切、详情按钮标记、撤销、空状态跳转都不重置；点击已激活人员直接 `return`，不重绘不重播动画。实测：小满 → 标记唯一待取 → 空状态「小满没有待取件」+「查看已取件」+ 计数 `2/2/0` → 查看已取件（tab=picked, filter=mei, 列表 4 件）→ 撤销后计数 `3/2/1`、p2 回到待取；划切路径同样通过。 |
| 空状态自然文案 | `emptyHTML()` 新增 `acctTotal = 账户全部状态包裹数`：`acctTotal===0` → 「{name}还没有快递 / 名下的快递到站后，会出现在这里。」无跳转按钮；有待取空/有已取空 → 「{name}没有待取件」/「{name}还没有已取件」+ 原文案 + 仅另一页签有件时显示跳转按钮。mock 中两位人员都有包裹，零包裹分支通过代码审查（逻辑简单），小满待取清空分支已自动化实测。 |
| 无障碍 | 容器 `role=group aria-label=按人员筛选`；按钮 `aria-pressed` + 动态 `aria-label`；Tab 可达 3 个按钮；`:focus-visible` 用 `outline:2px solid var(--ink); outline-offset:2px`（白色容器/彩色滑块上都可辨）；40px 视觉按钮 + `::after inset:-2px 0` 扩到 44px 热区；点击后按钮节点不重建，焦点保持。空状态跳转后焦点移到新激活页签（本轮补）。 |
| 布局鲁棒 | 320 / 360 / 375 / 390 / 1280 / 844×390 均 `scrollWidth == innerWidth`（桌面扣除滚动条），三段未溢出；390 下每段 118px，内容约 70–78px 宽，`white-space:nowrap` 不换行；人员条增高 8px 被 header/页签/list-head 间距微调吸收，390×844 三张待取卡仍一屏内。 |

### 2A.2 详情底部留白：根因与防回归

- **实际表现**：上轮原型本身无大空白，但移植版出现「更新时间下方一大块空白（待取/已取均如此）」。最可能的移植偏差是面板高度不贴合内容（固定高度 / `min-height` / `.detail { flex:1 }` 在固定高父级中撑满 / 底部 padding 重复加到外层）。本轮把原型改成对该问题更鲁棒的结构：
  1. `.detail` 默认 `flex: 0 0 auto`，不再吃剩余空间；底部 padding 仅 `20 * var(--u)`（390 宽 = 20px）。
  2. 只有 `scrollable = naturalH > maxH + 0.5`（`maxH = max(240, vh - 58 - 16)`）时，才把 `.morph`、`.panel` 写为固定 `Hp = maxH` 并加 `.is-scroll`，此时 `.panel.is-scroll .detail { flex:1 1 auto; min-height:0; overflow-y:auto }` 才生效。
  3. 非滚动时 `morph/panel` 内联高度保持 `auto`，`Hp = naturalH`，面板高度 = hero + detail 内容自然高度；每次打开 `resetOverlay()` 清空上次内联高度与 `.is-scroll`。
- **实测**：390×844 待取：`Hp=409.58`、detail 258.63、scrollH/clientH=259/259、末控件底→面板底 **20.00px**；已取：`Hp=407.58`、detail 256.63、257/257、**20.00px**；375/360/320 因 `--u` 等比分别为 19.16 / 18.31 / 16.09px，全部无内部滚动；844×390 时 `is-scroll=true`、detail 257/165 可滚。`更新时间/取件时间` 行之后是复制按钮行 + 标记/已取件状态行（约 112px）+ 底部 20px，总计约 132px；不存在额外空白。
- **残余风险**：Space 移植若给 `.panel` 设置 `height:100vh`/`min-height` 或把 `.detail` 改回 `flex:1` 仍会复现，已写入 `INTEGRATION.md` §0.2 对照清单，回传时请逐项核对。

### 2A.3 切换后立刻点击的竞态（本轮新发现并修）

- **问题**：旧 `.list-enter` 同时做 `translate3d(0,8px,0)→0` 与 opacity（260ms）。在筛选/页签切换后 260ms 内点卡片，`openDetail` 测得的是动画中的卡片矩形（纵向偏移最多 8px 且 opacity 未满）；浮层从偏移点起飞，源卡片隐藏后与浮层落点错位，且列表其余仍淡入。
- **修复**：`@keyframes listIn` 只保留 `opacity: 0 → 1`（220ms）；卡片矩形自切换第一帧起稳定，浮层起点=卡片布局矩形。切换的动态感继续由页签滑块 280ms、人员滑块 280ms + 底色 220ms、NumberFlow 数字滚动承担。
- **验证**：筛选切到 小明→全部 后下一帧立即点第一张卡，冻结 t=0：`tapRect {left:16, top:250.578, w:358, h:165.72}`，面板 hero `{left:16, top:250.578, w:358, h:165.77}`，偏差 ≤0.05px；转场属性仍只有 transform×3 + opacity×3 + clip-path×1；决策守卫未改。
- **附加修正**：空状态「查看已取件/查看待取件」点击后 `switchTab(tab,{focus:true})` 把焦点交给激活页签（原先按钮被重绘后焦点掉到 body）；撤销 Toast 的「撤销」点击后，若浮层关闭且焦点在 body，同样 `focusActiveTab()`（键盘/鼠标撤销后 `activeElement` 均为激活页签，筛选保持）；未激活人员按钮点击无副作用；间距微调（header 16 / tabs 10 / people 10 / list-head 9）抵消人员条 +8px 高度。

### 2A.4 第二轮回归/验收增补

- [x] 初始 390×844：人员条 `全部 3 / 小明 2 / 小满 1`，滑块 x=18/136/254、宽 118；页签 `3/6`；列表 3 张；`scrollHeight=844`。
- [x] 筛选 小明：滑块滑到 x=136px 位置；列表 `p1,p3`；列表头「小明 · 2 件待取」；摘要「小明 · 待取 2 件 · 已取 3 件」；页签 `2/3`；切已取：滑块不动、人员计数 `6/3/3`、列表 `p5,p7,p9`、页签 `2/3`；切回待取：人员计数 `3/2/1`。
- [x] 小满 → 详情标记 → 空状态 / 查看已取件 / 撤销 / 划切 / 再撤销：筛选每次保持 `mei`，计数与摘要同步，空状态按钮跳转后筛选保持、焦点到激活页签。
- [x] 详情底部：待取/已取均 `gap=20.00px`、无内部滚动、`detail.scrollHeight == clientHeight`；375/360/320 等比 19.16/18.31/16.09px；横屏 `is-scroll=true` 可滚动；打开/关闭仍正常。
- [x] 立即点击：筛选切换后下一帧点击，t=0 对齐；关闭末帧与列表像素 diff = 0；中途反向缩放连续；无 console/pageerror。
- [x] 滑块禁用态/焦点态：`aria-pressed`、`aria-label` 随页签更新；键盘 Tab 顺序包含 3 个人员按钮；激活文字/图标对比度全部 ≥4.5。


---

## 2B. 第三轮增补（配色/平台色 · 缓存与持久化 · 乐观回滚 · 登录态过期）

> 最终成品：`index.html` 约 140 KB（gzip 约 39 KB）；vendored 库与许可证未变，增量来自人员筛选、持久化/同步逻辑、配色调整与注释。

> 对应 `USER-NOTE.md` 12:33/12:34 补充：配色更高级、驿站/丰巢不同颜色标识、持久化/缓存/体验优化。核心转场与手势参数未变。

### 2B.1 配色升级与平台色区分

- **色板迁移**（已落地）：背景 `#f3efe9 → #f2ede6`（去黄、更稳）；主文字 `#1f1b17 → #1d1915`；次要/三级 `#655d55 / #726960`；强调 `#b4532f`（文字 `#964326`）；小明主色/浅底/文字ink/滑块 = `#be5f3a / #f8ece5 / #9a4325 / #a84f2d`；小满 = `#2e7c6c / #e7f2ee / #1f6155 / #20695b`；待取 `#8f5514 on #faefdd`；已取 `#4b6658 on #e9f0ec`；遮罩 `rgba(26,20,15,.38)`、Toast `rgba(29,25,21,.92)`、详情组 `#f7f3ee`。统一冷暖和饱和度，无渐变。
- **平台色**（已落地）：菜鸟驿站 = 靛蓝 `#2b4a88` on `#e9eef9` + 图标底 `#31569f`；丰巢柜 = 梅子紫 `#783e5e` on `#f4e9f0` + 图标底 `#88496e`；徽标文案从「菜鸟/丰巢」改为「菜鸟驿站/丰巢柜」并加重字重（680），卡片与面板 hero 顶部同时生效。蓝/梅子色只用于平台徽标与图标，不用于按钮、页签、滑块、状态；与账号色（陶土/玉绿）、状态色（琥珀/鼠尾草）色相全部错开；**账号色条仍保持账号色**，不因平台色改变共享元素逻辑。
- **对比度复核**：ink/bg 15.0、ink2/bg 5.55、ink3/bg 4.62；菜鸟 7.41、丰巢 6.70；待取 5.31、已取 5.43；小明头像字 5.66、小满 6.32；滑块白字 5.50 / 6.50（全部 17.47）；强调色文字 5.8–6.1；非文本圆点/焦点描边 ≥3:1。
- **回传核对**：SVG `ICON.cainiao/fengchao` 的方底/图案色与 `BRANDS.name` 已同步；若 Space 用 Tailwind，请把这组值写进 theme，不要保留旧 `#eef2fe/#fff4d6`（丰巢黄会与待取琥珀冲突）或旧图标色。

### 2B.2 缓存与持久化策略（存什么、多久、何时失效）

| 存储 | 内容 | 生命周期 / 失效 |
|---|---|---|
| `kd.cache.v2` | `{ schemaVersion:2, savedAt, syncedAt, loginState, parcels }`（清洗后的 ParcelVM 列表；无 cookie/token/手机号） | 不按时间自动清空，保留 last-good；`schemaVersion!==2`、空/非法清洗结果、`clearLocalCache()` 时丢弃；`loginState='expired'` 也保留并如实缓存 `expired`；每次标记/撤销/同步成功回写 |
| `kd.ui.v1` | `{ v:1, tab, filter, scrollY, savedAt }` | 全会话保留；`v!==1` / tab/filter 非法则忽略并回到 pending/all/0；切页签或筛选时 `scrollY` 归 0 后写入；滚动 140ms 防抖写入；关闭浮层解锁后写回 |
| 内存态 | `syncState`（inFlight、lastManualAt、模拟失败标记）、overlay、Toast、礼炮 | 不持久化；刷新后手动冷却与浮层/Toast 重置 |
| 软过期 | `CACHE_SOFT_TTL = 10min`（仅决定是否后台 revalidate，不阻止显示） | 可见性变化/60s 定时检查超过软过期则静默同步；`syncedAt` 更新但数据无差异不重绘 |
| 首屏同步 | 首帧渲染后 500ms 静默 `runSync('auto')` | 修改/差异仅在远端不同时经 `replaceParcelsFromRemote` 清洗->比较->重绘；浮层打开期间暂不替换 |
| 手动刷新 | 单飞 + `SYNC_COOLDOWN_MS=30s` | 冷却内「刚刚已更新」；`inFlight` 时「正在同步…」；网络错误保留缓存并提示；`expired` 时提示重新扫码且不发起请求 |
| 本地存储不可用 | try/catch 静默降级为内存态 | 不影响本次使用；刷新后回到种子数据（Space 无缓存时走骨架屏） |

**启动流程复查**：缓存解析在首次 `renderAll` 之前同步完成；初始渲染 `animate:false`（不再有 list-enter 淡入造成的空/半透明首帧）；`renderSyncBanner()` 与 `scroll` 恢复在首帧后立即执行；首屏后台同步只动 `syncedAt`/缓存，不触碰 scroll 与 DOM（数据相同）。实测刷新后 `tab/filter/scrollY=260` 与列表 6 张恢复；标记 p1 后缓存/刷新仍为 picked，后台同步不回退。

### 2B.3 乐观更新 + 失败回滚（标记已取件）

- `commitMark(id)` 顺序：本地 `pending→picked`（记录 `stamp = pickedAt` 与 `prev`）→ `renderAll` → `saveCache` → 带「撤销」Toast → `mockRemoteMark(id, stamp)`（320ms 模拟远端）。成功无额外闪烁；失败仅当 `q.status==='picked' && q.pickedAt===stamp` 时回滚到 `pending`、恢复 `prev.pickedAt/updatedAt`、重绘、写缓存、Toast「标记失败，已恢复到待取件」（`AUTH_EXPIRED` 为「登录已过期，标记未保存」并显示过期条）。用户已撤销或重新标记（stamp 不同）时迟到失败不覆盖新状态。
- 实测 `failNextMark()`：乐观帧 p2=picked、列表 [p3]、人员计数 [1,1,0]；约 320ms 后 p2=pending、列表 [p2,p3]、人员计数 [2,1,1]、页签 [2,7]、缓存 p2=pending、Toast「标记失败，已恢复到待取件」。正常成功路径刷新后状态保持。
- 残余风险 / Space 迁移：原型 mock 在请求成功前已把 picked 写入 localStorage，若页面在远端失败返回前被关闭，重开缓存会暂时是乐观态；Space 建议在缓存条目上加 `syncPending/outbox` 标记与重试队列，并让后台 sync 以服务器最终态覆盖。原型远端成功后未记录 outbox；撤销发生在远端成功之后时，真实 Space 需补发取消标记/回滚接口（幂等键），文档 §3 已列。

### 2B.4 登录态过期与 last-good

- `simulateLoginExpired()` → `syncState.loginState='expired'`、缓存写入 `expired`、`#syncBanner` 显示「当前为上次同步数据 · 登录已过期，请重新扫码」；数据不清空。刷新后缓存 `loginState=expired` 从首帧恢复且 banner 仍在，列表仍显示 last-good。手动刷新/`runSync` 返回 `AUTH_EXPIRED`，不覆盖 parcels；自动/定时同步在 expired 时不再发起请求。`restoreLogin()` 或真实重新扫码成功后写回 `valid` 并隐藏 banner。复查时修掉一个竞态：首屏自动同步在途（500ms 启动）时若模拟登录过期，原实现会被随后到达的成功响应重新写成 `valid` 并隐藏 banner；现在 `runSync` 记录启动时的 `syncState.loginEpoch`，`simulateLoginExpired/restoreLogin` 会自增 epoch，在途结果若 epoch 不匹配直接丢弃（不改 syncedAt/loginState/不渲染）。
- 网络失败（`simulateSyncFailure`）返回 `NETWORK`：不清空缓存、不改 `loginState`，手动刷新 Toast「网络不太稳定，请稍后再试」；自动同步静默吞错。
- 残余风险：Space 的真实重新登录流程在 2.5 主机（见 §3），Space 只能提示与触发；banner 出现会新增约 50px 高度，列表顺延属于预期状态变化；旧数据时间应在文案或详情内明确。

### 2B.5 第三轮回归结论

- 配色/平台色：截图与计算对比度均达标；丰巢徽标不再使用会与待取琥珀混淆的黄色，改为蓝/梅子紫双平台识别；账号色条/人物滑块保持账号色。
- 缓存/UI：刷新恢复 tab=picked/filter=all/scrollY=260 + 6 张卡片；缓存数据刷新后保留已取状态；首屏不闪空（animate:false + 同步读缓存）。
- 乐观/同步/登录过期：失败回滚、过期 banner 刷新保持、手动刷新 30s 冷却、单飞与网络失败保留缓存全部通过；无 console/pageerror。样式体积仍为单文件（见下）。
- 未覆盖：真实远端延迟/多标签并发写、IndexedDB 配额、Space 的 outbox 重试与跨设备登录过期联动（§3 给方案）。


---

## 2C. 第四轮增补（蓝白配色 / 四地点色 / 人员下拉 / 取件码回归 / Floating UI / 缓存 v3）

> 第四轮成品规模：`index.html` 约 189 KB（gzip 约 54 KB）；第五轮后约 197 KB（gzip 约 55 KB）；第六轮后约 215 KB（gzip 约 60 KB）；第七轮切卡修复后约 218 KB（gzip 约 61 KB，见 §2F）。其中内联开源组件（NumberFlow 15.8 KB/5.2 KB gzip、canvas-confetti 24.9 KB/6.9 KB gzip、Floating UI DOM 21.6 KB/8.6 KB gzip，含许可证）约 66 KB / gzip 约 21–24 KB。核心转场/手势参数未变。

### 2C.1 配色升级：蓝白体系 + 四类地点标识（直接落地）

| 维度 | 结果 |
|---|---|
| 基准 | 浅灰蓝底 `#f2f5f9` + 纯白卡 `#ffffff` + 面板信息组 `#f7f9fc`；主文字 `#1d2129` / 次要 `#5b6575` / 三级 `#65707f`；主色蓝 `#1677ff`，填充按钮/强文字 `#0b67ec`（白字 5.04:1），浅蓝 tint `rgba(22,119,255,.10)`；描边 `rgba(29,33,41,.08)`；阴影统一冷调 `rgba(15,23,42,…)`；无渐变。暖灰陶土 token 全部删除（§0.4 历史）。 |
| 状态 | 待取 `#0f5cd1` on `#e8f2ff`（5.35:1，浅蓝 = 选中/标签色）；已取/成功 `#0f7b3f` on `#e7f6ed`（4.79:1，少量绿色只作成功/已取）。警示条 `#9a5b00` on `#fff4e6`（5.0:1，仅登录过期）。 |
| 地点标识 | `brand` 字段改 `location`（`cainiao/fengchao/guard/door`），徽标直接写「菜鸟驿站 / 丰巢柜 / 门卫室 / 家门口」+ 16×16 内联 SVG：蓝 `#0f67e8/#e8f2ff`、橙 `#b45309/#fff2e0`、紫 `#5b3fd6/#efeaff`、青绿 `#0b7a6b/#e3f5f1`；文字对比度 4.50 / 4.55 / 5.72 / 4.64:1；class `.loc-*` 取代旧 `.brand-cainiao/.brand-fengchao`；卡片和详情共用 `heroHTML()`，徽标始终一致。 |
| 账号色 | 动态色板 6 组：玫红 `#c2255c/#9f1a48`、靛蓝 `#3b5bdb/#2f49b8`、青蓝 `#0b7285/#075b6b`、石墨 `#5c5f66/#3f4349`、莓紫 `#9c36b5/#7c2a91`、橄榄 `#5c7a1e/#466015`（tint 见 INTEGRATION §0.6）；`colorIndex` 写入缓存；色条/头像/下拉圆点用 color/tint，白字 thumb 对比度 4.93–6.40。 |
| 协调性审查 | 主色蓝只用于交互/选中，地点四色只用于徽标+图标，状态蓝/绿只用于状态胶囊，账号色只用于色条/头像/下拉点；同一卡片「左账号色条 + 右地点徽标 + 状态胶囊」互不复用色相语义；紫色门卫室/青色家门口/橙色丰巢/蓝色菜鸟在截图均一眼可分；无渐变、无装饰色。 |
| 布局 | 徽标 4 字仍与账号、状态同一行，320/360/375/390/430 不换行不溢出；详情信息行「驿站地址」改为「取件地点」以适配门卫室/家门口。 |

### 2C.2 人员筛选：下拉菜单 + Floating UI + 动态账号（直接落地）

| 维度 | 结果 |
|---|---|
| 组件替换 | 删除三段 `.people/.person-btn/.person-thumb`（含硬编码 fu/mei/小红、data-active 滑块），改为 `#peopleFilter`：`button#peopleTrigger`（当前人员头像/名 + NumberFlow 计数 + 旋转箭头）+ `div#peoplePopover`（`role=listbox` 选项列表 + 演示管理按钮）。不再出现 `小红` 或固定双人；`accounts` 动态生成选项。 |
| 定位 | **使用 `@floating-ui/dom 1.8.1`（MIT，bundled 21.6 KB min / 8.6 KB gzip，含 core/utils 许可）**：`computePosition(strategy:'fixed', placement:'bottom-start', middleware:[offset(6), flip({padding:12}), shift({padding:12}), size({padding:12, apply})])` + `autoUpdate({ancestorScroll, ancestorResize, elementResize})`；打开前只做一次 trigger 矩形预置，关闭调用 `stopAutoUpdate()`。不手写碰撞/翻转/边界逻辑。实测定位：390 宽 trigger `[16,172.58,358×44]` → popover `[16,223,358×250.5]`；320 宽 `[13,213,294×250.5]`；844×390 横屏自动限高 155.4、菜单列表可滚，`bottom=378.4 < 390`，`flip+shift+size` 后仍在视口内；1280 桌面 `[454,223]` 对齐；所有宽度 `scrollWidth==innerWidth`。 |
| 动态增删 | 初始 accounts = `u1 小明`(demo:false) + `u2 小满` / `u3 阿树`(demo:true)。菜单底部「演示」组：`＋ 添加人员`（从未使用名字池取 林乔/知夏/…，分配未占用 colorIndex，生成 1 待取 + 1 已取包裹，地点轮换四类，自动写入缓存）与 `－ 移除末位`（移除最后一个 demo 账号及其全部包裹；若筛选正是它则回退 all；更新缓存/计数/焦点；无 demo 时禁用，小明永不可由该按钮移除）。实测：加林乔 u4 → 选项 `全部人员5/小明1/小满2/阿树1/林乔1`（已取页签）；选林乔 → 列表 d4b/切换待取 d4a；移除林乔/阿树/小满 → 选项仅 `全部人员2/小明2`（待取），删除当前筛选回退 all；再添加得到 u5 小满并恢复；刷新后账号与菜单保持。 |
| 计数与联动 | 选项与触发器计数 = 当前页签 × 该人员（合并四类地点）；待取页签下即各人待取件数（初始 4/2/1/1），已取页签自动变 4/1/2/1；`aria-label` 同步写「{name}，待取/已取 N 件」。切页签/划切/详情标记/撤销后筛选不变；点击选项应用筛选、列表淡入 220ms（仅 opacity）、滚动归顶并 `saveUi()`。 `ensureFilterValid()` 在账号被删除时回退 all；`kd.ui.v2` 恢复前校验 filter 是否仍存在。 |
| 键盘/无障碍 | trigger：`aria-haspopup=listbox`、`aria-expanded`、`aria-controls=peopleListbox`、动态 `aria-label`；Enter/Space 开合，ArrowDown/Up 打开并聚焦选中/末项；listbox 内 ArrowUp/Down/Home/End 移动焦点并 `scrollIntoView({block:'nearest'})`；Enter/Space 原生 click 选择；Escape 关闭并回焦 trigger；Tab 离开由 `focusout` 关闭；`document pointerdown` 捕获阶段点外关闭；选项 `role=option aria-selected aria-label`；管理按钮独立 `role=group`。实测键盘全链路与 Esc 焦点归还通过，无控制台报错。 |
| 动效/性能 | 仅菜单开合 `menuIn 170ms`：opacity + translate3d(-5px→0) + scale(.98→1)；箭头 rotate 180° 220ms；选中项/悬浮背景 transition 120ms；全部 transform/opacity，无布局属性；`prefers-reduced-motion` 全局压到 0.01ms。Floating UI 的 autoUpdate 只在菜单打开期间存在，关闭即清理；无泄漏的 ResizeObserver/IntersectionObserver。 |
| 兼容/兜底 | 若 `window.FloatingUIDOM` 未加载才使用 trigger 矩形兜底定位（正常路径始终 Floating UI）；`peoplePopover.hidden` 时 CSS `display:none` 不占合成层；打开详情/切页签自动关闭菜单。 |
| Space 改造 | 把 `accounts` 来源换成真实账号 store（id/name/colorIndex），不要写死姓名分支；`state.filter` 用 account.id 或 'all'；下拉可直接用 `@floating-ui/react`（或顶栏浮层）+ 现有 listbox 语义；管理按钮仅原型演示，生产应移除或接到人员管理页；选项计数 `facetCounts(tab)` 复用。 |

### 2C.3 取件码「消失」回归：根因审查与硬规格

**移植版症状**：截图显示「取件码未下发，去菜鸟 App 查看」，但同一包裹此前显示正常。**审查判断**：最可能是数据清洗/映射把「`authCode` 仅当 `showAuthCode === true` 才保留」写成了严格布尔门禁，而真实响应中 `showAuthCode` 可能为 `"true"`、`1`、缺失或与 authCode 不同步；或只映射了单一 `pickupCode` 字段；或空同步结果覆盖了 last-good。必须在归一化、缓存、同步覆盖三处同时修。

**原型已落地的规则（`index.html`）**：
- `extractPickupCode(raw)` 候选顺序：`stationOrderPickUpCode` → `stationOrderPickupCode` → `pickUpCode` → `pickupCode` → `packageStation.authCode` → `packageStation.stationOrderPickUpCode` → `packageStation.pickUpCode` → `packageStation.pickupCode`；取第一个 trim 后非空字符串。
- **`showAuthCode` 不参与 code 是否保留的判断**（不检查 true/"true"/1/false/缺失）；它只能做诊断，绝不能过滤现有 authCode。
- `normalizeRawParcel`：`code = raw.code(trim) || extractPickupCode(raw)`；不强制 code 非空（空码仍展示包裹，但 UI 显示未下发）。
- `sanitizeCachedParcels(list, accounts)`：校验失败只丢弃损坏条目；`code` 不参与有效性判断；`raw.code` 为空时重跑 `extractPickupCode(raw)`；整个清洗结果为空则返回 null，**不覆盖 last-good**。
- `replaceParcelsFromRemote(next)`：`sanitizeCachedParcels(next, accounts)` 为 null（空数组/全非法）时 return false；**同步 0 件不覆盖现有 parcels、地点、取件码**。同步返回空时应保留 last-good 并提示上次同步时间。
- UI：有码时大字显示（31px）并可点按/按钮/键盘复制，Toast「取件码已复制」；所有候选为空才显示 `.code-empty`「取件码未下发」（18px 次要文字），复制 Toast「取件码未下发，可到菜鸟 App 查看」，不伪造。
- 已取件同样按「任一有值必须显示」保留历史取件码（覆盖旧 README 的「已签收 authCode 不写入」口径：不在清洗层清除已有码）。

**实测（Chromium 151）**：
- p2 `authCode: A3-0712` + `showAuthCode:"true"`（字符串）→ 显示并复制成功；p4 `authCode: 5-201` + `showAuthCode:1`（数字）→ 正常；p6 `authCode: B1-0421` 且 `showAuthCode` 缺失 → 正常显示（未被丢）；p3 `stationOrderPickUpCode: 门-03-12`、p5 `pickUpCode`、p7/p8 `pickupCode` 全部正常；p3 详情 `gap=20px`、复制成功；已取 p8 家门口详情取件码 `3-502` 正常。
- 调试提取：authStrTrue / authNum1 / authMissing / authFalseStillKept 均返回对应码；`applyRemote` 将 p4 改为 `code:''` 但带 `packageStation.authCode: K-9-88` + `showAuthCode:false` → 仍提取并显示 `K-9-88`；所有字段皆空的 p3 → 「取件码未下发」，复制 Toast 正确；`applyRemote([])` 返回 false，4 张卡与 p1 码保持不变。

**Space 侧修复清单（按优先级）**：
1. 在 ingest/normalize（Node/TS 或 Python）使用同一候选顺序；删除 `showAuthCode === true` 对 code 的门禁（仅保留诊断字段）；unit test 覆盖 `"true"` / `1` / 缺失 / `false` / 四种字段名 / 全空。
2. 同步返回 `[]` 或全量清洗后为空：不写 `parcels.json`/缓存；保留 last-good；发射 `EMPTY_REMOTE_SUSPECT` 指标并提示「上次同步于…」；仅当后端明确全量清空事件才允许覆盖。
3. 缓存读写保留 `code` 与原始候选字段二选一；schema 迁移不能丢；读取后仍归一化一次。
4. 日志只记录字段存在性/类型，不打印码值；UI 有码绝不显示未下发文案。
5. 已取历史码展示策略：按「任一有值必须显示」实现；若产品坚持隐藏需另开字段，不在清洗层丢。

### 2C.4 缓存 schema v3 / 动态账号 / 第四轮回归

- `kd.cache.v3`（schemaVersion 3）保存 `{schemaVersion, savedAt, syncedAt, loginState, accounts, parcels}`；`kd.ui.v2`（v2）保存 `{v, tab, filter, scrollY, savedAt}`；旧 key 自动忽略。缓存恢复顺序：accounts → parcels（account 必须存在、location 合法、code 保留/extract）→ UI filter 校验。
- 测试：刷新后 `tab=picked/filter=u2/trigger=小满,2/cards=p6,p8/accounts=3` 恢复；`kd.cache.v3` 含 accounts；划切 p1 后 filter 保持 u1、trigger `小明/1`、撤销恢复 `小明/2`；失败回滚 trigger 计数 3→4 与选项一致；登录过期刷新后 banner 与 4 张卡仍在、loginState=expired；`t0` hero 与卡片矩形仍对齐（`[16,250.578,358,165.771]` vs 卡片 `165.72`）；核心转场未改动。
- 残余风险：4 张待取卡在 390×844 下页面高约 1020，需要滚动（符合真实列表）；`demo` 账号管理仅原型演示，Space 生产不可暴露；localStorage 不适用于多用户共享设备或敏感取件码长期明文，Space 应使用按账号命名空间隔离的 IndexedDB/服务端缓存并在登出时清理（但 last-good 保留策略仍生效）。

### 2C.5 开源复用（第四轮）

| 能力 | 采用 | 许可 / 体积 | 说明 |
|---|---|---|---|
| 浮层定位（人员下拉） | `@floating-ui/dom 1.8.1` + core/utils | MIT / 21.6 KB min，8.6 KB gzip | `computePosition` + offset/flip/shift/size + autoUpdate；不手搓定位；许可证内联。React Space 用 `@floating-ui/react` 对应。 |
| 数字滚动 | NumberFlow 0.6.2 | MIT / 15.8 KB / 5.2 KB gzip | 页签 + 触发器计数；选项内计数因菜单重绘用轻量纯文本，避免重建自定义元素；仍保留库用于可见滚动。 |
| 礼炮彩带 | canvas-confetti 1.9.4 | ISC / 24.9 KB / 6.9 KB gzip | 未变。 |
| 未引入的 React 组件 | Sonner / cmdk / Input OTP / Embla / dnd-kit / DayPicker / Dropzone / TanStack Table / Floating UI React | — | vanilla 单文件无法直接复用 React 组件；当前功能只需下拉/Toast/数字/礼炮；Space React 侧用对应 React 库替换自研 Toast 与下拉即可。 |

### 2C.6 第四轮回归清单

- [x] 蓝白配色 + 四地点徽标/图标/颜色；4 张待取卡分别覆盖 菜鸟驿站/丰巢柜/门卫室/家门口；账号色条区分三人；对比度达标。
- [x] 人员下拉由 Floating UI 定位；390/375/360/320/1280/844×390 不溢出且在视口内；横屏自动限高可滚；打开/关闭不残留 autoUpdate。
- [x] 动态账号：添加林乔（u4）→ 菜单/计数/包裹即时出现；选中筛选；移除当前人员回退 all；逐一移除至仅小明；再次添加 u5 小满；刷新后保持。
- [x] 键盘/外点/Esc/focus 归还/aria-expanded/option 焦点全部通过；无写死姓名或固定双人。
- [x] 取件码八种字段/类型变体与全空/空远端用例通过；有码大字显示+复制；无码才显示未下发文案。
- [x] 详情底部 gap=20px、主元素 t0 对齐、缓存 v3/UI v2 持久化、失败回滚、登录过期条恢复均通过；无 console/pageerror。
- [ ] 真机 Safari/WebKit 仍需按 INTEGRATION §9 复核（Floating UI 在 Safari visualViewport/键盘弹出场景、backdrop-filter/clip-path 帧率）。


---

## 2D. 第五轮增补（顶部小圆钮筛选 + 加号添加流程，删除全宽横栏）

### 2D.1 改动与审查

| 维度 | 实现 / 结论 |
|---|---|
| 删除横栏 | 页签下方 `.people-filter` 整块及宽触发器（`.trigger-avatar/.trigger-label/.trigger-count/.trigger-chevron` 与旧 CSS）全部删除；页签后直接 `listHead → 卡片`。390×844 首卡 y 从上轮约 250.6 上移到 **196.58**，首屏多露内容；无死 CSS/无重复 DOM。 |
| 顶部按钮组 | `.top` 左侧日期/标题/摘要，右侧 `.top-actions` 三个 40×40 圆钮（人员筛选、加号添加、刷新），`gap:6px`、`align-items:center`；`::after inset:-2px` 44px 热区；默认浅蓝 tint 圆底 + 蓝色线性图标，与蓝白体系一致；`aria-expanded` 态加外圈。390 实测按钮 x=240/286/332、y=42.28；360/375/320/横屏/1280 均不换行不溢出（320 摘要自然两行，控件不重叠）。 |
| 人员筛选按钮状态 | 全部：默认 people 图标无角标；选中某人：账号 tint 圆底 + 1.5px 账号色内环 + 首字（`peopleTriggerIcon`）+ 右下角账号色计数角标（当前页签该人件数，白字 10px，2px bg 描边），`has-filter` 类；`aria-label` 同步「人员筛选：{name|全部人员}，{待取|已取} N 件，展开菜单」。实测小满：底色 `rgb(237,240,255)`、字色 `rgb(47,73,184)`、首字「满」、待取角标 1 / 已取角标 2，刷新后恢复；删除当前人员后恢复 people 图标、`badge.hidden=true`。 |
| 菜单 | 内容/键盘/外点逻辑保持不变：`全部人员` + 动态 `accounts`（账号色点 + 名字 + 当前页签计数）；移除操作保留在底部单个 `－ 移除末位演示`；添加操作从菜单移出到顶部加号。Floating UI 改为紧凑宽度 `min(272px, 100vw-24px)` + `placement:'bottom-end'` + `offset(8)/flip/shift/size` + `autoUpdate`；首帧用 trigger 矩形右对齐预置；关闭清理。实测 390 菜单 `[12,90,272×250.5]`、320 `[12,91,272×250.5]`、844×390 `[235,90,272×250.5]`、1280 `[446,90,272×250.5]`，全部在视口内；焦点仍在选中选项，Esc 关闭回焦小圆钮。 |
| 加号添加流程 | `#addPersonBtn`（加号圆钮）打开 `#addPopover`（`role=dialog`, 300px 宽，Floating UI `bottom-end/offset(8)/flip/shift/autoUpdate`），内容动态显示下一位演示人员（林乔/知夏/…）；确认按钮 `添加演示人员 {name}` 点击后 `addDemoAccount()` → 新账号 + 2 个虚构包裹 → 重绘/缓存/Toast/焦点回加号；添加后菜单选项即时包含新人。键盘 Enter/Space/ArrowDown 打开、聚焦确认按钮、Enter 确认；Escape/focusout/外点/切页签/打开详情自动关闭并清理 autoUpdate。满 12 人或无名可取时按钮禁用并显示上限说明。实测键盘流程、点外关闭、Escape 焦点归还通过；320 宽加号弹层 `[12,91,296×182.6]`、390 `[26,90,300×182.6]`、1280 对齐按钮右缘均不出界。 |
| 动态移除与焦点 | 菜单内「－ 移除末位演示」仍可连续移除演示人员；全部移除后只剩小明、按钮禁用，焦点落到选中选项/触发器；若筛选人员被移除自动回退 all；再加人按钮恢复。实测移除 4 次后 `accounts=[小明]`、`options=[全部人员1, 小明1]`、`removeDisabled=true`、焦点「全部人员 1」；小圆钮无筛选状态。 |
| 性能/清理 | 顶部按钮无新增长期层；菜单/加号弹层各自仅在打开期间持有 `autoUpdate` 与 CSS `transform/opacity` 开合动画（170ms），关闭即清理并 `hidden`；两个弹层互斥打开；小圆钮角标为普通文本，避免在 40px 控件内重建 NumberFlow 元素。无 layout 动画。 |
| 文档 | `INTEGRATION.md` 新增 §0.11（布局、按钮状态、添加流程、Floating UI 参数、回归）并置顶提示；§0.7/§2C.2 的横栏描述为历史版本。 |
| Toast 避让 dock | `.toast` `bottom` 由 `calc(var(--safe-bottom) + 22px)` 改为 `calc(var(--safe-bottom) + 92px)`（+70px），统一的 `#toast` 让复制/标记/撤销/同步失败/移除等所有 Toast 同时避开 Muse 底部 dock 栏；`z-index:80`、`role=status aria-live=polite`、3.6s 自动隐藏不变。若实际 dock 高度不同，仅调此一处；详见 INTEGRATION §0.12。 |

### 2D.2 第五轮回归

- [x] 顶部无横栏；三圆钮 + 标题左/按钮右；390 首卡 y=196.58；320/360/375/844×390/1280 顶栏高度/宽度无溢出、无重叠。
- [x] 小圆钮全部态=people 图标、无角标；选中态=首字+账号环+计数角标（随页签 1↔2）；删除当前人员/撤销等状态同步；持久化后恢复（tab=picked, filter=u2, icon 满, badge 2）。
- [x] 人员菜单 Floating UI 定位、动态账号、选项计数、键盘/外点/Esc、移除末位/焦点回退通过；菜单在右对齐后 shift 留 12px 边距。
- [x] 加号弹层键盘（Enter 打开 → Enter 确认）、Escape/外点/焦点归还、添加后账号/菜单/Toast、满额禁用通过；Space 生产入口（扫码/导入 Cookie/丰巢）在文案中标注。
- [x] 旧成果回归：t0 主元素对齐（卡片 `[16,196.578,358,165.72]`，hero `[16,196.578,358,165.771]`）；详情 gap=20.00px；取件码提取/空态、蓝白配色/地点四色、缓存 v3、失败回滚、划切等逻辑未改动；无 console/pageerror。
- [ ] 真机 Safari 待复核：Floating UI `visualViewport` + 键盘弹出时小圆钮菜单/加号弹层位置、`backdrop-filter` 性能（沿用 §2C.6）。


---

## 2E. 第六轮增补（Toast 复位 / 手势阈值 / 手指进程切卡 / 同步自动庆祝）

> 最终成品（第七轮后）：`index.html` 约 218 KB（gzip 约 61 KB）；第三方库未新增；mock 全虚构。

### 2E.1 Toast 位置（撤销 dock 避让）

- 用户确认从侧栏打开无 Muse dock，`.toast` 的 `bottom` 由 `safe-bottom + 92px` 恢复为 **`safe-bottom + 22px`**；统一影响复制、标记、撤销、同步失败、过期提示等全部 Toast。实测复制提示底边距视口 22.0px。§2D.1 末项关于 92px 的记录作废（历史）。

### 2E.2 手势仲裁复查与阈值

| 问题 | 根因 | 修复 |
|---|---|---|
| 经常识别为下滑/其他动作 | ① touch 只监听 touchmove；Chrome 在触屏小幅移动（约 <15px）时只派发 pointermove 不派发 touchmove，12px 斜划完全不进入切卡态，松手后反被当 click 打开详情；② 纵向阈值过严（20px / 220ms / 0.8px/ms 且从 touchstart 计时），先按住再甩或稍慢快划直接失败；③ 横向/斜向门槛 0.82、12px 偏高 | ① 触屏/鼠标/笔统一 Pointer Events 跟踪，`touchmove` 非 passive 仅在已认领后 preventDefault 阻止滚动；② 横/斜：`|dx| >= |dy|*0.6 && |dx| >= 10px`；③ 纵向：`dist>=14 && 自首次移动 <=200ms && 移动窗口平均速度>=0.5px/ms`（长按后再甩不计入速度）；④ 鼠标/笔 8px 任意方向；⑤ 完成阈值 56→44px；⑥ `moveStartT` 首次移动才记时。 |
| 慢滚被误切 / 快划不触发 | 同上 | 慢滚（约 0.15–0.35px/ms）不满足 0.5 阈值 → 浏览器滚动并 `pointercancel` 清理；快甩首步 ≥14px 且窗口速度高 → 认领并 preventDefault 后续 touchmove。实测触屏 3 连跑：慢上滑滚 93px 不切；快下甩 3/3 成功切卡；斜向 12px 3/3 立即认领；横向 96px 3/3 成功；tap 正常打开详情。 |
| 点击/复制受影响？ | 认领后需抑制 click | 未认领且位移 ≤8px 走原生 click；已认领或位移 >8px 设 420/320ms 抑制；短划回弹后不误开详情；详情复制/按钮不受影响。 |
| 指针捕获 | 之前鼠标/触控笔用 capture，触屏若 capture 可能干扰滚动 | 仅非 touch 调用 `setPointerCapture`；触屏依靠原始 target + window 监听；`pointercancel` 一律走 `finishGesture(cancelled=true)`。 |

**残余风险**：高速纵向滚动起手若单次移动≥14px 且窗口速度 ≥0.5px/ms，可能被判定为快甩（与「任意方向快划」的固有取舍）；当前通过「首次移动后才计时 + 200ms 窗口 + 0.5 速度」把常规慢滚区分开。真机可按手感微调 `SLASH_VERTICAL_MIN_SPEED`（0.45–0.6）。

### 2E.3 切卡跟随手指进程：实现审查

| 项 | 实现 / 审查结论 |
|---|---|
| 交互效果 | 认领即生成 `.cut-stage` 两片固定切片（原卡片 `visibility:hidden`，`.cut-face` 克隆内容同圆角阴影）；切线经过手指起点、方向随当前位移实时变化（互补多边形 clip-path）；张开量 `progress = dist / clamp(0.26*W, 84, 120)`，每片 ±`n * progress * clamp(0.056*W, 14, 20)` 并旋转 ±1.6°；手指不动就停在当前张开态（实测按住 350ms transform/角度不变、仍 pending、无礼花/无 Toast）。 |
| 松手判定 | `dist >= 44px` → `finishCut`：立即 `fireConfetti`，两半 WAAPI 340ms 飞离掉落（±法向 `max(90,0.26W)` + 下坠 `max(150,0.8H)` + 旋转 ±6° + opacity 0），+280ms `commitMark`（沿用乐观更新/撤销/远端失败回滚），+120ms 清理 stage 与 `cutSet`；`dist < 44px` → 230ms 弹性合拢（无标记/无礼花），+245ms 清理；`pointercancel` 同合拢；`prefers-reduced-motion` 跳过切片/礼花，松手达标直接 commit。 |
| 性能 | 拖拽期间仅更新 2 个 `.cut-half` 的 transform 与 clip-path；**没有 rAF 时间动画**（完全由指针事件驱动），无布局属性动画、无新布局读取（卡矩形认领时缓存）；切片 fixed 在独立 stage，原卡片隐藏避免重绘/重影；清理时移除 stage、类名、cutSet。代价：每帧两次 polygon clip-path 更新，仅在手指滑动期间存在；真机需复核。 |
| 内存/泄漏 | `cut` 对象持有 stage 引用，cleanup 后 activeCut=null；springBack 的 WAAPI 动画随节点移除回收；定时器 `_finishTimer/_cleanupTimer` 在 flush/取消时清理（auto）；`beginGesture` 与 `click/openDetail` 由 `cutSet` 阻止重入；`finishCut` 的 onArchive 在 `finishCut` 重入时用 `finished` 防重。 |
| 已知取舍 | 切线穿过手指起点，会切出与划动位置对应的两片（可能是一小片+一大片）；如需严格过卡片中心可在 `applyCutGeometry` 中把 `localPx/localPy` 改成中心点，但会失去「划到哪切到哪」的随指感。 |

### 2E.4 同步自动庆祝：状态机审查与风险

- **迁移识别**：`replaceParcelsFromRemote` 仅在本地 `cur.status==='pending'` 且远端 `np.status==='picked'`（同 id）时挂起；手动 `commitMark` 后本地已经 picked，后续远端确认 picked 不触发；实测手动标记后 applyRemote 不出现 stage/queue。空远端仍 `return false` 保留 last-good 与取件码。
- **挂起与队列**：`autoCelebration.held` 保存远端 picked 快照，本地暂保持 pending + `state.cutSet` 占位（阻止点击/划切/打开详情），列表与计数在动画归档前显示原待取卡；`queue` 顺序取件，最多 1 个 `.cut-stage`（实测 p1→p2 顺序，maxStages=1，约 2s 完成）。自动播放期间无手动「已移入已取件」Toast，也不走 mockRemoteMark，直接 `archiveHeld` 写回缓存。
- **单件时序**：lead 90ms（若卡片不在视口先 smooth scrollIntoView 等 320ms）→ 310ms rAF 自动切线（沿切点与方向 `(1,-0.34)` 逐帧 `addTrailPoint` 绘刀光）→ `finishCut` 喷礼花、两半 340ms 掉落 → +280ms 归档渲染 → +120ms 清理 → 150ms 间隔下一件。
- **不播放/打断规则**：已取页签、筛选外、页面隐藏、减少动态 → 同步时直接归档不建 stage（实测 picked 页签 p4 无 stage、filter=u2 时 p1 无动画、p3 有动画、reduce 无 stage）；切换页签/筛选/打开菜单/页面隐藏/宽度变化 → `flushAutoCelebrations()` 取消 rAF/定时器/stage 并把所有 held 直接归档（实测动画中切已取页签：p3 立即 picked、stage 移除、无后续动画）；`replaceParcelsFromRemote` 在手势/切卡/浮层/自动队列/菜单打开时返回 false 延后到下次同步。
- **缓存与失败面**：挂起期间 `saveCache()` 可能暂存 pending（重开页面后由下一次同步再次识别迁移，自愈）；Space 建议把 held 快照与 outbox 一起持久化，避免离线刷新丢失远端 picked；自动庆祝动画不改变取件码规则、缓存清洗或登录过期逻辑。
- **可调试**：`__KD__.simulateRemotePicked(ids)`、`applyRemote(list)`、`autoState()`、`flushAuto()`；`runSync` 原型 mock 不产生远端差异，Space 在真实同步成功后调用 `replaceParcelsFromRemote` 即接入自动庆祝。
- **残余风险**：自动动画中用户点顶部圆钮/刷新等仍可触发（openPeopleMenu/openAddPopover 会自动 flush；refresh 只同步时间）；若真实同步频繁在动画中到达会因 guard 被跳过，依赖下次同步；自动动画无撤销（远端态）；真实设备仍需验证 clip-path/切片性能与 Safari Pointer Events 行为。

### 2E.5 第六轮回归

- [x] Toast 22px（复制成功提示实测）；旧 92px 规则已移除。
- [x] 切卡：按住保持张开、松手达标才掉落+礼花+标记；短划回弹不标记；刀光跟随；正常点击/触屏 tap 打开详情；撤销恢复。
- [x] 阈值：慢纵滚只滚动；快纵甩切卡（3/3）；斜向 12px 立即认领（3/3）；横向 96px 切卡（3/3）；无 console/pageerror。
- [x] 自动庆祝：单件自动切割→礼花→归档；两件串行且最多一个 stage；已取页签/筛选外/减少动态直接归档；动画中切页签 flush；手动标记不重复触发；空远端不覆盖。
- [x] 既有功能：顶部三圆钮/加号流程/菜单/蓝白配色/四地点/取件码提取/缓存 v3/详情转场与 20px 底距保持（本轮冒烟通过）。
- [ ] 真机 Safari/WebKit 实机复核（Pointer Events 触屏轻滑、touchmove preventDefault 时机、clip-path 切片帧率、自动庆祝观感）。


---

## 2F. 第七轮增补（真机切卡重影/歪斜/刀光错位修复）

### 2F.1 缺陷审查

| 真机现象 | 代码层原因 | 修复 |
|---|---|---|
| 两半像两张完整卡叠影，取件码/站名/单号/按钮双份 | 旧版 `.cut-half` 同时持有 `translate3d/rotate`、`will-change: transform, opacity` 与每帧变化的 `clip-path: polygon`；WebKit 对同层 transform+clip+will-change 的合成存在裁剪失效/坐标错位风险，导致两片完整 `.cut-face` 全部可见。且 `.parcel-card:active { scale(.994) }` 过渡中测量 rect 得到 356.78px（非 358），切片位置/宽度偏移。 | ① 外层 `.cut-half`：仅 `translate/rotate` 2D + `border-radius:22px; overflow:hidden`，**移除 will-change/translate3d/clip-path**；② 内层 `.cut-face`：只负责白底/inset 描边 + `clip-path`（同时写 `-webkit-clip-path`），不参与 transform；③ 互补多边形在认领时只写一次，拖拽/自动过程中不再改 clip；④ 移除卡片 `:active` 缩放；⑤ 先加 `.is-splitting { visibility:hidden }` 再 append stage；⑥ stage `isolation:isolate`，z-index 55 位于 blade canvas 60 之下。 |
| 切片旋转/错开过大、文字支离 | 张开量用累计路径 `dist`（手抖/绕路很快到 1），每半 20px + 1.6° 旋转，飞离 ±6°；切线角度逐帧重算导致多边形摆动。 | 净位移 `travel` / `clamp(0.24W,78,108)`；每半最大 `clamp(0.026W,6,10)`≈9.3px（总缝≤18.6px）；按住旋转 ±0.45°，飞离法向 `0.22W`、下坠 `0.7H`、旋转 ±3.5°；切线在认领时固定（过手指起点 + 认领方向），不逐帧重算；松手判定改用净位移 ≥44px。 |
| 刀光位置与切线对不上 | 旧刀光连手指实际轨迹点，与直线切线分离。 | 刀光取手指在固定切线上的投影点并限制在两交点内；松手达标时沿整条切线补 7 点全段闪亮；刀光配色改蓝白以匹配主题；自动庆祝也使用 `cut.span`。 |

### 2F.2 验证与残余风险

- **互补性**：拖拽中读取两片 clip：`areaA+areaB=59327.8` vs 卡片 `59327.3`；3780 个网格点 `both=0, neither=0`；外层宽高 `358×165.719`；原卡片 `visibility:hidden`，无第三份可见卡；350ms 按住 transform 不变、p1 仍 pending、无 toast/礼花。
- **刀光**：7 个轨迹点到切线最大垂直距离 `0.00003px`；自动 mid 帧 clip 与轨迹同线。
- **流程**：松手达标 → 礼花 + 两半 340ms 飞离 + 280ms 标记 + 120ms 清理；短划 34px → 回弹不标记；自动庆祝仍正常——均通过，且无 console/pageerror。
- **Safari 残余风险**：本机无法运行 WebKit 自动化（缺系统库）；分层与 `-webkit-clip-path` 是针对 WebKit 合成裁剪的规避，但真机仍需按 INTEGRATION §0.14 / §9 复核。若真机仍异常：优先真机对比「去掉外层 border-radius/overflow」与「保留外层、clip 内层」两种组合；避免恢复 `will-change`/3D transform/clip 同层与逐帧改 clip。其他残余：clip-path 静态不再逐帧重绘，性能应优于旧版；两片克隆面会短时增加 2 份卡片 DOM（约几十个节点），400ms 内清理；`pointercancel` 回弹依赖浏览器事件，真机需验证。
- **保留项**：顶部圆钮/加号、蓝白配色、四地点、取件码规格、缓存 v3、自动庆祝队列/flush、Toast 22px、详情转场 20px 底距全部未改动；无新增依赖。最终 `index.html` 约 218 KB（gzip 约 61 KB）。

### 2F.3 第七轮回归清单

- [x] 切卡两半互补裁切：无重叠/无遗漏网格点、面积和=卡片面积；屏幕仅两片切片，原卡片隐藏。
- [x] 外形不再歪斜：按住最大每半 ~9.3px、旋转 0.45°；350ms 静止；圆角/白底/文字清晰、无重复文字。
- [x] 刀光沿固定切线（投影点轨迹误差 0.00003px），松手全段闪亮；蓝白发光。
- [x] 短划回弹/取消不标记不礼花；松手达标飞离+礼花+标记；自动庆祝自动沿同一结构切开并归档。
- [ ] 真机 Safari/WebKit 复核（§0.14 检查点）。


---

## 3. Space 现有代码优化清单（按收益排序，标注风险）

> 架构依据：`kuai-di-login/README.md`（家中 2.5 主机扫码登录 + 菜鸟 MTOP + `parcels.json`；脚本命令 `start/poll/finalize/sync/status`；字段 `logisticsStatus`、`logisticsStatusDesc`、`packageStation.showAuthCode/authCode`；`_m_h5_tk`/TOKEN 过期自动重签最多 3 次；README 建议 cron 10–30 分钟 `sync`；退出码 2/3/4/6）。Space 源码不可见，以下为落地建议；**不要改动现有 `kuai-di-login/` 脚本与 cookie 除非按清单评审后决定**。

### 3.1 排名总表

| 排名 | 优化项 | 收益 | 风险 | 工作量 | 建议优先级 |
|---|---|---|---|---|---|
| 1 | **数据清洗与状态归一化**（状态白名单、`showAuthCode` 约束、去重、稳定 ID、schemaVersion） | 高（防错码/混页签/重复卡片/已签收取件码泄漏） | 低–中（去重 key 需确认） | 中 | P0 |
| 2 | **同步频率与防抖**（主机 `flock` 单飞、原子写、退避；Space 可见时才轮询/去抖手动刷新） | 高（减少 MTOP 调用与风控面、省电） | 低–中（数据最多延迟一个周期） | 中 | P0 |
| 3 | **登录态过期显式状态机**（区分 AUTH_EXPIRED/RATE_LIMIT/NETWORK；保留 last-good；UI 提示重新扫码） | 高（避免静默空列表与无意义重试） | 中（需要 UI 联动/告警） | 中 | P1 |
| 4 | **丰巢发码冷却与幂等**（服务端 60s/次数上限、`retryAfter`、客户端倒计时） | 高（防刷短信/被封/重复发码） | 中（接口限频规则未实测） | 中 | P1 |
| 5 | **错误文案分级映射**（人话 + 单一行动；原始错误只进日志） | 中高（信任感、可恢复性） | 低 | 低 | P1 |
| 6 | **可观测性与运维**（sync 心跳、lastSuccessAt、告警、日志脱敏、last-good 备份） | 中高（故障可发现、可回溯） | 低 | 低–中 | P1 |
| 7 | **客户端请求/渲染去抖**（visibility 驱动 SWR、AbortController、selectors memo、大列表虚拟化） | 中（减少无效请求/渲染） | 低 | 中 | P2 |
| 8 | **前端依赖与包体整理**（Space 用 React 版 Sonner/NumberFlow、动态 import canvas-confetti、去掉 vendored 副本、补深色/无障碍回归） | 中（首包更小、体验一致） | 低 | 低–中 | P2 |

### 3.2 数据清洗与状态归一化（排名 1 · 收益最高）

**做法：**

1. 在 `sync` 写入 `parcels.json` 前（Python）或 Space 读取后（TS）建立**唯一归一化层**，并加 schemaVersion/generatedAt；两者只选一处为主，另一处只做运行时防御。
2. 状态白名单映射：

```ts
// normalize.ts（示意）
const PENDING = new Set(['AGENT_SIGN', '待取件']);
const PICKED  = new Set(['SIGN', '已签收']);

export function normalizeParcel(raw: any, account: 'fu' | 'mei'): ParcelVM | null {
  if (!raw || typeof raw !== 'object') return null;
  const rawStatus = String(raw.logisticsStatus ?? '').toUpperCase();
  const status = PICKED.has(rawStatus) || raw.logisticsStatusDesc === '已签收'
    ? 'picked'
    : PENDING.has(rawStatus) || raw.logisticsStatusDesc === '待取件'
      ? 'pending'
      : null;
  if (!status) return null; // 未知状态不猜，记录日志后跳过

  const stationRaw = raw.packageStation ?? {};
  const showCode = stationRaw.showAuthCode === true;
  const code = status === 'pending' && showCode
    ? String(stationRaw.authCode ?? '').trim().slice(0, 32)
    : ''; // 已签收的历史 authCode 不写入 pickupCode
  const tracking = String(raw.mailNo ?? '').replace(/\s+/g, '').toUpperCase();
  const courier = String(raw.companyName ?? raw.courierName ?? '').trim().slice(0, 20);
  if (!tracking) return null;
  const station = String(stationRaw.name ?? stationRaw.stationName ?? '驿站').trim().slice(0, 40);
  // ...address / hours 同样 trim + 截断；手机号等无关 PII 不进入 VM
  const id = stableHash(`${account}|${tracking}|${courier}`); // 稳定 ID，不用下标
  const updatedAt = toEpochMs(raw.updateTime ?? raw.gmtModified ?? raw.signTime) ?? Date.now();
  return {
    id, account, brand: inferBrand(raw, station), station,
    address: String(stationRaw.address ?? '').trim().slice(0, 80),
    hours: String(stationRaw.hours ?? '').trim().slice(0, 40),
    code, courier, tracking, status, updatedAt,
    pickedAt: status === 'picked' ? (toEpochMs(raw.signTime) ?? updatedAt) : null,
  };
}
```

3. 去重：同一账号下 `(tracking, courier)` 为业务唯一键（若后端有更稳定 parcelId 优先用 parcelId）；状态冲突时按「已签收优先 + 更新时间新者优先」保留一条，**确保同一包裹不会同时出现在待取和已取**。注意跨账号同一单号可能是两个人各自的包裹，key 必须带 account。
4. 输出排序固定（待取 `updatedAt` desc，已取 `pickedAt` desc）；不输出 `undefined`/空对象；已取记录设置保留期（如 60/90 天），防止文件无限增长。
5. **风险**：去重 key 若选错可能误合并（例如同一快递单号拆成多个子包裹）；先只记录「疑似重复」日志观察一周再启用强制合并。`authCode` 仅在 `showAuthCode === true` 时保留（与 README 实测一致）；历史签收码不写入 `pickupCode`。

**原型对应**：`heroHTML` 对空取件码显示 `—` 且不伪造；`parcels` 单一数据源 + 派生过滤；`id` 稳定（mock 固定 id）。Space 需把上述归一化放到真实数据入口。

### 3.3 同步频率与防抖（排名 2）

**现状判断：** `kuai-di-login` 的 README 已给出方案 B（cron 每 10–30 分钟 `sync`）且 `tb_login.py` 每次 `sync` 都直连 MTOP。主要风险不是「15 分钟太慢」，而是**并发重复同步、失败无退避、前端多标签/高频刷新/聚焦触发额外同步**。

**主机侧（2.5）建议：**

```cron
# 单飞（flock -n），避免上一轮网络慢时下一轮叠加；输出脱敏日志
*/15 * * * * flock -n /tmp/kuai-di-sync.lock /usr/bin/python3 /home/user/muse/kuai-di-login/tb_login.py sync >> /home/user/muse/kuai-di-login/sync.log 2>&1
```

- `sync` 内或 wrapper 加：最短触发间隔（例如 60s 内重复手动触发直接返回缓存）、指数退避（连续失败 2/4/8 个周期，最长 1 小时）、锁文件、原子写（已有）与 `parcels.last-good.json` 备份；仅在成功后替换 `parcels.json`，失败不覆盖 last-good。
- 增加元数据（与包裹列表分开或同文件）：`syncedAt`、`lastAttemptAt`、`lastErrorClass`、`consecutiveFailures`；不写 cookie/取件码到日志。
- 若 Space 能主动推送/拉取，优先事件驱动（sync 成功推送摘要）+ 15 分钟兜底，而不是 Space 定时 SSH 频繁拉取大文件。

**Space/客户端建议：**

- 使用 SWR 思路：先渲染本地缓存快照，后台 revalidate；`dedupingInterval: 60_000`；`refreshInterval` 仅页面可见时生效（`document.visibilityState === 'visible'`），`focusThrottleInterval: 60_000`；切回前台若距上次同步 > 60s 才触发一次。
- 手动刷新做 leading 防抖 + 冷却：点击后按钮进入 loading，至少 600ms 视觉反馈；30s 内重复点击只提示「刚刚已更新」而不发新请求；并发请求用 AbortController/单飞 Promise 合并。
- **不要**在卡片 hover、页签切换、筛选切换、打开详情时触发同步；这些操作只读本地状态。
- 推荐节奏：主机 cron 10–15 分钟；Space 可见时 60–120s 检查一次是否有新快照（读文件/推送即可，不直连 MTOP）；手动刷新冷却 30s；页面隐藏完全停止。
- **风险**：最长延迟 = cron 周期 + 退避周期，UI 必须显示「更新于 X 分钟前」并保留手动刷新，避免用户以为实时。cron 与 Space 不要同时各跑一份 `sync`，否则仍会双倍调用 MTOP。

**原型对应**：`resize` 已做按需重绘；列表/页签/筛选切换只做本地计算；`refreshBtn` 原型只做旋转与「已是最新」mock，Space 应替换为上述 SWR/mutate。

### 3.4 登录态过期处理（排名 3）

**已知：** `tb_login.py` 在缺 `unb` / IV 拦截 / MTOP 失败时退出码 2，`sync` MTOP 失败退出码 6；`_m_h5_tk`/TOKEN 过期会自动重签最多 3 次并回写 cookie。`status` 只输出非敏感摘要。

**建议：**

1. **错误分类**（在 `sync` 退出码基础上细化，可通过 `status.json` 非敏感字段暴露给 Space）：

```text
AUTH_EXPIRED   缺 unb / FAIL_SYS_SESSION_EXPIRED / IV 落地页 / cookie 失效（退出码 2）
TOKEN_EXHAUSTED 自动重签 3 次后仍 TOKEN_EMPTY/TOKEN_EXPIRED（退出码 2 或专门子码）
RATE_LIMITED   MTOP 限流/验证码/风控（新增子码，避免无脑重试）
NETWORK        超时、DNS、5xx（可重试）
DATA_INVALID   MTOP 成功但返回结构异常/全量解析失败（不覆盖 last-good）
```

2. **状态机与数据保留**：

```text
loginState: valid → auth_expired(relogin_required) → valid（重新扫码成功）
- AUTH_EXPIRED：不写空 parcels.json；保留 last-good；停止/降频 sync；只告警一次；Space 显示
  「菜鸟登录已过期，取件码可能不是最新，请重新扫码」+ 更新时间 + 重试/去登录入口。
- NETWORK：保留 last-good；指数退避；不打扰用户或仅在超过 3 个周期无成功时提示。
- RATE_LIMITED：退避更久（>=30–60 分钟），不立刻重新登录（登录不能解决风控）。
- 成功：清除过期状态，更新 syncedAt，通知 Space revalidate。
```

3. **重新登录流程**：复用现有 `start`/`poll`/`finalize`；只允许 2.5 主机执行；`poll` 二维码过期（退出码 3）与超时（4）要有明确状态回写；`finalize` 幂等；Space 不接触 cookie。
4. **告警与可观测**：`status.json` 写 `loginState/lastSuccessAt/lastErrorClass/consecutiveFailures`；外部监控在 `lastSuccessAt` 超过 45 分钟（3×周期）时提醒；日志只输出 cookie 名称列表、`ret`、数量（沿用 README 约定），绝不输出 cookie/取件码。
5. **风险**：重新扫码需要人工（家里手机/二维码），不能自动完成；提示过于频繁会打扰，应在状态变化时只提示一次并保留 UI 横幅；不要因为一次网络超时就判定登录过期（先做重试与分类）。

**原型对应**：单文件 mock 无登录态；原型把 `showAuthCode` 缺省/空码安全降级显示 `—`，为 Space 展示「登录已过期/数据过期」留出信息位（详情信息组可加同步状态行）。

### 3.5 丰巢发码冷却（排名 4）

> 原型范围不含丰巢验证码输入（主任务未要求）；这部分是 Space 开码流程的优化项。若后续用 `USER-NOTE.md` 提到的 Input OTP 组件，请同时落实以下冷却与幂等。

**建议规则：**

| 层级 | 规则 |
|---|---|
| 服务端（权威） | 同一账号 + 取件码/柜机 + 手机号哈希：两次发码最小间隔 **60s**；每 10 分钟最多 3 次、每小时最多 5 次；每个验证码最多尝试 5 次；验证码 TTL 10 分钟；重复提交用 idempotency key 去重，不重复触发下发；被限流时仍返回 `retryAfter` 时间戳 |
| 客户端 | 倒计时基于服务端 `retryAfter`（不是本地 `setTimeout`，刷新/重进页面仍准确）；发送按钮禁用并显示「N 秒后可重新发送」；验证中按钮 loading 防连点；组件卸载/切页清定时器；失败按错误类型给出可操作提示 |
| 日志与隐私 | 日志只记录脱敏手机号/结果/冷却命中，不记录验证码与完整手机号 |

**伪代码（客户端）：**

```ts
const [nextSendAt, setNextSendAt] = useState<number>(0);
const [now, setNow] = useState(Date.now());
useEffect(() => {
  if (nextSendAt <= now) return;
  const t = setInterval(() => setNow(Date.now()), 500);
  return () => clearInterval(t);
}, [nextSendAt, now]);
const cooldown = Math.max(0, Math.ceil((nextSendAt - now) / 1000));

async function sendCode() {
  if (sending || cooldown > 0) return;
  setSending(true);
  try {
    const res = await api.sendHiveCode({ parcelId, idempotencyKey: crypto.randomUUID() });
    setNextSendAt(res.retryAfter ?? Date.now() + 60_000);
    toast.success('验证码已发送');
  } catch (e) {
    if (e.code === 'RATE_LIMITED') setNextSendAt(e.retryAfter ?? Date.now() + 60_000);
    toast.error(errorCopy(e));
  } finally {
    setSending(false);
  }
}
```

**风险**：丰巢/服务商真实限频阈值未知（README 未记录），60s/5 次为保守起点，需实测调整；服务端限流必须存在，不能只靠前端倒计时；若验证码由第三方直接下发，注意不要重复计费/重复发码。

### 3.6 错误文案（排名 5）

建立统一 `errorCopy(code)` 映射；**原始错误码只进日志**，UI 只展示一句人话 + 一个主要行动；不使用「操作失败」「系统异常」这类无信息文案；不展示 cookie 名、token、栈信息。

| 场景 / 错误 | 建议文案 | 行动 |
|---|---|---|
| 网络超时 / 离线 | 网络不太稳定，稍后再试 | 重试 |
| 登录过期 / 缺 unb / IV 拦截 | 菜鸟登录已过期，请重新扫码 | 去登录 / 稍后提醒 |
| MTOP 限流 / 风控验证 | 查询有点频繁，请稍后再试 | 知道了（自动退避） |
| 同步数据暂未更新 | 当前显示的是 HH:mm 的数据 | 手动刷新（冷却中显示倒计时） |
| 丰巢发码冷却 | 验证码发送太频繁，请 N 秒后再试 | 按钮禁用 + 倒计时 |
| 验证码错误/过期 | 验证码不正确或已过期，请重新获取 | 重新获取（遵守冷却） |
| 标记已取但后端失败 | 没标记成功，包裹还在待取件里 | 重试 |
| 重复标记已取 | 这件快递已经取过了 | 无（幂等成功态） |
| 驿站未返回取件码 | 驿站暂未提供取件码，请以短信或驿站现场为准 | 复制单号 / 刷新 |
| 剪贴板失败 | 复制失败，请长按选择文本 | 无 |
| 未知错误 | 出了点小问题，请稍后再试 | 重试（日志带 requestId） |

**原型对应**：复制成功/失败、空取件码、标记已取/撤销、刷新「已是最新」均已使用短句 + 行动；`copyText` 失败不会静默。Space 需要把 `sync` / MTOP / 丰巢接口错误码接入统一映射。

### 3.7 可观测性与运维（排名 6）

- 在 2.5 主机写非敏感状态文件 `status.json`（权限 600）：`lastAttemptAt`、`lastSuccessAt`、`lastErrorClass`、`consecutiveFailures`、`totalPending`、`totalPicked`、`loginState`。Space 只读这个摘要 + `parcels.json`（或推送摘要），不接触 cookie。
- 每次 `sync` 日志只输出：时间、耗时、`ret`、状态码分类、包裹总数/待取数；不输出取件码/单号/cookie（沿用 README 约定）。
- 原子写 + 每次成功前备份 `parcels.last-good.json`；`sync.log` 做简单轮转（logrotate 或截断），避免写满 /home。
- 告警：连续 3 个周期无成功 → 通知用户（Space 内提示或站内消息），并附带最后成功时间；恢复后发一次「快递已恢复同步」。
- **风险**：状态文件与 `parcels.json` 可能被 Space 读到写入一半——继续用 rename 原子替换；监控告警频率要限流，避免每 15 分钟轰炸。

### 3.8 客户端请求/渲染去抖（排名 7）

- 所有列表派生（tab/filter/counts/summary/empty）用 `useMemo`/selector，不在每次渲染重新 `filter().sort()` 大数组；卡片组件 `React.memo`，回调稳定（`useCallback`），列表 `key=parcel.id`。
- 页签/筛选切换不做网络请求；不做「每次 focus 都重同步」；页面隐藏停止定时器；详情打开期间冻结当前 parcel 快照，关闭后再合并最新数据，避免转场中主元素内容变化。
- 真实数据 > 50 条时列表虚拟化（或分段渲染）；划切 Canvas 仍只保留一个全局实例，不在每个卡片内建 Canvas。
- **风险**：虚拟化与「任意方向划切」手势结合时要确保 pointer capture 不受滚动容器回收影响；先以数据量决定是否需要。

### 3.9 前端依赖与包体整理（排名 8）

- Space React 版本用 `Sonner` 替换自研 Toast；用 `@number-flow/react`（或 `number-flow` 自定义元素）替换内联 NumberFlow；礼炮继续用 `canvas-confetti` npm 包并在首次划切/打开详情后 `import()` 懒加载。
- 删除原型中的 vendored 内联脚本，避免与 npm 包重复；保留 `INTEGRATION.md` 中的许可证与参数表。
- 增加深色模式 token（可选）与 VoiceOver 回归；在 Space 构建中保留转场 CSS 的 `@supports` 回退。
- **风险**：升级 React 版本或引入 Sonner 时可能影响 Space 现有全局样式；Sonner 的 Toaster 只挂一次并限定 z-index/主题变量。

---

## 4. 尚未解决 / 需要真机或 Space 配合的事项

1. **WebKit/Safari 自动化未执行**：本机 WebKit 二进制缺 `libxcb-glx.so.0` 等系统库；Chromium 结果不能完全代表 Safari。`clip-path` 与 `backdrop-filter` 的合成帧率需在 iPhone 真机用 Web Inspector Timelines 复核，验收清单见 `INTEGRATION.md` §9。
2. **Space 源码不可见**：§3 的优化清单基于 `kuai-di-login/README.md` 的已知字段/命令/退出码；接入前需核对 Space 实际的数据同步方式（SSH 拉取 / 推送 / 直连 MTOP）和前端框架版本。
3. **原型刷新为 mock**：`refreshBtn` 只演示旋转与「已是最新」；Space 要对接真实同步与错误态。
4. **Space 集成后 `window.__KD__` 移除**；vendored 库替换为 npm 依赖。
5. **真实数据清洗与去重 key 需用线上数据观察**：先用日志记录疑似重复，再启用强制合并；已签收包裹不写历史取件码已在原型/映射规则中约束。
6. **丰巢真实限频未实测**：60s/5 次为保守默认，服务端限流必须做，不能只靠客户端倒计时。
7. **登录态重新扫码是人工流程**：无法在 Space 内全自动完成；需要清晰的状态横幅与最后更新时间。
8. **深色模式 / VoiceOver 听测**未在本版范围内完成；需要时可按现有变量与验收清单补齐。

---

## 5. 回归检查清单（后续改动必跑）

- [ ] 打开 t=0：面板 hero 与源卡片同矩形（left/top/width/height）；源卡片不可见；无重影。
- [ ] 展开中途（约 90/180ms）：主元素只有一份；无白色空板；无阴影板外露；色条紧贴左边缘。
- [ ] 收起全过程：无提前空白、无最后一秒空白；结束后列表与打开前一致、滚动位置保持。
- [ ] 展开中途点遮罩/关闭/Esc：缩放与位移连续，无跳变；收尾状态 `closed`、overlay hidden、app 非 inert。
- [ ] 配色/平台色：菜鸟驿站（靛蓝徽标）与丰巢柜（梅子紫徽标）一眼可分；账号色条仍为账号色；无渐变；文字/徽标对比度达标。
- [ ] 缓存/首屏：刷新后直接出上次数据并恢复 tab/filter/滚动位置（无空列表、无淡入白屏、无跳版）；后台静默同步不闪屏。
- [ ] 标记已取件乐观更新：成功刷新仍保留；模拟失败回滚计数/列表/缓存并 Toast；撤销后迟到失败不覆盖。
- [ ] 登录过期：banner「当前为上次同步数据 · 登录已过期，请重新扫码」保留 last-good；刷新后仍在；恢复登录后消失；手动刷新 30s 冷却与网络失败提示正确。
- [ ] Toast 位置：复制/标记/撤销等提示底边距为 safe-area + 22px（侧栏打开无 dock，不遮不偏）。
- [ ] 切卡（真机重点）：按住跟随张开时两半沿**同一条切线互补裁切**，无整卡叠影/双份文字按钮、无明显歪斜；原卡片彻底隐藏；刀光严格贴合切缝；松手达标飞离+礼花+标记、不足回弹；自动庆祝同样无重影。
- [ ] 手势：慢速纵向滚动不误切；快速纵向甩动必切；横向/斜向 10–12px 即认领；详细阈值见 INTEGRATION §0.13.2。
- [ ] 自动庆祝：同步（真实 pending→picked）在待取页签且匹配筛选时自动切卡+礼花再归档；多件顺序播放不重叠；已取页签/筛选外/减少动态直接归档；手动标记不重复触发；切换页签/筛选/隐藏立即 flush 归档。
- [ ] 顶部紧凑栏：无人员筛选横栏；标题/摘要左、三个 40px 圆钮（人员 / 加号 / 刷新）右；选中人员时小圆钮显示首字 + 账号环 + 计数角标，全部时显示 people 图标；加号弹层可添加演示人员并映射 Space 扫码/Cookie/丰巢入口；菜单与加号弹层不超出视口。
- [ ] 蓝白配色与四类地点标识：菜鸟驿站（蓝）/丰巢柜（橙）/门卫室（紫）/家门口（青绿）徽标与图标在卡片与详情可一眼分辨；账号色条/状态色不混用；无写死「小满」等真实姓名。
- [ ] 人员下拉：触发器显示当前人员+当前页签计数+箭头；Floating UI 定位在 320–1280 与横屏都在视口内；菜单项带账号色点+计数；外点/Esc/Tab 关闭；键盘可上下选择；动态添加/移除人员菜单即时更新并持久化。
- [ ] 取件码：authCode + showAuthCode 为字符串 "true"/数字 1/缺失/false 均显示；stationOrderPickUpCode/pickUpCode/pickupCode 均显示；全空才显示未下发；空远端/0 件同步不覆盖 last-good 与已缓存取件码。
- [ ] 人员筛选 全部/小明/小满：滑块 280ms 顺滑移动、账号色与当前页签计数正确（待取页签下=各自待取件数）；菜鸟+丰巢合并；切页签/划切/标记/撤销后筛选保持；320–1280 无溢出。
- [ ] 空状态：待取清空「{name}没有待取件」+「查看已取件」；零包裹「{name}还没有快递」；跳转后焦点落在激活页签。
- [ ] 详情面板：更新时间/取件时间下方无大块空白；待取/已取底部到最后一个控件均为约 20px（390 宽 20.00px）；横屏才出现内部滚动。
- [ ] 筛选/页签切换后立即点卡片：起点仍对齐原卡片矩形（无 8px 偏移错位）。
- [ ] 详情无「物流轨迹」字样；复制取件码/单号（按钮、点按、键盘 Enter/Space）均成功并 Toast；无真实敏感值。
- [ ] 划切：横向、斜向、快速纵向可用；慢速纵向拖动只滚动；划切后不误开详情；撤销恢复正常。
- [ ] 减弱动态：无位移/缩放/裁切动画、无礼炮/刀光；减弱透明度：无模糊仍可读。
- [ ] 键盘：Enter 打开，焦点顺序正确并循环，Esc 关闭后焦点回卡片；Tab 键可达取件码/单号复制。
- [ ] 375 / 360 / 390 / 430 / 1280 宽度与 844×390 横屏：不横向溢出、不破版、关闭按钮可点。
- [ ] 控制台无报错；`document.getAnimations()` 中无布局属性；无未清理的 rAF/计时器。
