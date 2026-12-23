---
name: lessons-learned-loop
description: >-
  Load before any code change, UI fix, or refactor in this project, and again before reporting completion. Drives the five-stage workflow (propose, review plan with skills, code, review code with skills, verify) and carries the verified tool library: skill choice per problem, skill sources, shadcn reuse, duplicate-logic scans, real-browser UI measurement, and turning every user-reported bug into a failing test.
agent_created: true
---

# 经验教训闭环

用户原话（2026-12-07）：「有很多技能可以帮助你，该用哪些技能请更新到项目与 skill 中」。

这份技能不是抽象原则清单，是**五阶段工作流 + 用实战验证过的工具库**。每个阶段有明确的动作、该调的技能、完成判据。

## 何时加载

- **接到任何代码/UI 改动需求，第一件事**——不是出错之后
- 用户说「没修好 / 又出现了 / 你又忘了用技能」
- 准备汇报前（执行阶段 5）

## 为什么规则写了还会违反（必读）

2026-12-05 用户级记忆就写了「出方案前必须调技能」，2026-12-07 本技能就写了「改完 UI 必须评审」。
但 12-09 一整天，每次都是用户提醒后才调用——**规则存在 ≠ 执行**。

根因：这些规则在「需要主动读取的文件」里，而我在动手时没有去读。

**唯一可靠的解**：把流程变成**用户可见的填空表**，让用户能核对，让空表自己暴露遗漏。
两张表在 `AGENTS.md` 顶部（每次会话必定加载）：

- **接单检查表**：改动类需求开工前输出，等用户确认
- **交付检查表**：汇报前输出，任何一格空着就不许说「完成」

表格模板见 `AGENTS.md`「会话启动协议」。这里不重复，避免两处维护。

**自检**：这一轮我调用过 Skill 工具吗？没有 → 流程已断，立刻停手补做。

## 定位缺陷前先读规格（2026-12-09 血泪）

用户原话：「感觉你忘了我们这个网关程序是干什么的」。

一个 TARЕ 图片测不通，我花了几十分钟找凭证、写一次性脚本直调上游——方向完全错了。
真实原因：我绕过网关层直调 lane，设备头不对才报 `param is invalid`；走网关 `/api/test` 通道其实是通的。

**规则**：

1. 搞不清系统是干什么的，先读 README / SPEC / 架构图，不要凭印象
2. 用户说「这个功能本来是好的」时，先怀疑自己的测试方法，再怀疑代码
3. **测一个服务，就走它对外暴露的接口**——绕过一层测出来的结果不代表真实使用
4. 报「某通道不通」前，先用官方路径（管理页/网关接口）交叉验证一次

## 先看上游原始错误，再下结论（2026-12-09，同类错犯两次）

TRAE 图片「model 答无法确定」→ 我判定「图被丢」→ 提出要改架构（按能力切 function）。
真实原因：**1×1 测试图被上游 400 拒绝**（`width:1 must be larger than 10`），
网关把上游错误吞成空响应，模型只能瞎猜。改 16×16 就通了，只改两行。

同一个根因我误判了两次：

1. 第一次：直调脚本报 `param is invalid` → 我判定「凭据/通道问题」
2. 第二次：模型答「无法确定」→ 我判定「架构缺 multimodal 分组」

**规则**：

- 模型/下游说「看不到/无法确定」**不等于**数据没传过去；可能是上游拒绝了数据
- 下结论前，先抓**上游原始 HTTP 错误**（status + body），不要停在中间层的现象上
- 造测试数据要注意上游约束（尺寸/大小/格式下限），1px 图在很多视觉模型上非法
- 提出「需要改架构」之前，先证明最小的格式修正无效

## 源头与身份先查证（2026-12-11，用户当场纠正）

用户说「车道模型按钮」时，功能源头是车道的 `listModels()`；模型清单页的落盘目录只是消费方。
把消费方接给源头，数量在空目录时会变 0，但现有测试只测「读到了某个目录」，不会红。
**先画数据源方向，再写调用**：哪个端点负责远端拉取，哪个端点允许读本地，写进契约断言。

用户说「yanxiaoyu 这个账号」时，界面展示名已经在 `/api/state` 的 `accounts[].customName` / `displayName` 里；
用 `nickname` 或 userinfo 名去反问「你说的是不是这个账号」，等于把已知信息推回给用户。

**规则**：

- 报账号身份疑点前，先查状态接口的展示名，再查官方 `nickname` / userinfo；按用户看到的称呼定位账号
- 改「按钮数量 / 面板内容 / 目录清单」时，先问数据源方向：源头负责拉取，消费方负责展示偏好
- 数据源方向必须用结构断言锁住：源头路径不得出现消费方函数，消费方路径不得冒充源头

## 控件对比度：开关与选中态不能「暗淡/看不出区别」（2026-12-17）

用户先反馈「Switch 太暗淡」「外观浅色/深色没看到明显区别」，提亮到 36×20 + 深色反色滑块后又反馈
「浅色太丑，深色也好看不到哪里去」。根因是直接沿用 shadcn 默认样式（32×18.4、关闭轨道 `bg-input`
接近白底、滑块 `bg-background` 与轨道同色），第二次则是滑块几乎撑满轨道 + 深色反色滑块反直觉 + 粗边显重。

**规则**：

- **Switch 最终造型（Material 3 / Apple HIG / 主流 Web 折中）**：`ui/switch.tsx` 默认 `48×28`（sm `36×20`）、
  `24px` 纯白滑块（双主题统一白滑块，不再深色反色）、`border+p-px` 保留 2px 内边距、滑块 `0 2px 4px` 阴影 +
  hairline ring、200ms 过渡、`::after` 命中区实测 `62×50`（≥48px）、`cursor-pointer`、hover token、按压滑块 `scale(1.05)`；
  token：浅开 `#3f4790`（hover `#343a7e`）/ 关 `#9aa7b7`+边框 `#748395`（hover `#667789`），深开 `#707ce6`（hover `#808bee`）/
  关 `#465466`+边框 `#6c7d92`（hover `#7c8da3`）；`role=switch` 用 `aria-checked`，不再挂多余 `aria-pressed`。
  45 行模型表仍能容纳（1440 无横溢）；比例 1.71 比旧 44×24（1.83）更接近 Material 3 52×32（1.63）与 HIG 51×31（1.65）。
- **分段/单选选中态用主色实心**：ToggleGroup 选中态 `aria-pressed:bg-primary aria-pressed:text-primary-foreground aria-pressed:shadow-sm`，
  不再用与面板几乎同色的 `bg-muted`；外观选项加 Monitor/Sun/Moon 图标、分段容器（边框+面板底+间隙）和「当前外观：…」。
- **真机验收**：浅/深两主题、开启/关闭两态都截图目检 + 量 48×28/24px 滑块/命中区 ≥48×48/pointer/hover/按压；
  选中项背景等于 `--accent`、文字等于 `--on-accent`；契约 C-34/C-36 + UJ-07b/UJ-28/UJ-29 守卫。所有 Switch 走 `ui/switch.tsx` 单点生效。

## 主题必须单一真源：服务端持久化 + 首屏预置 + 即时切换（2026-12-17）

用户反馈「浅色主题不稳定，选定了浅色，页面没有立刻刷新，倒腾几下才刷新，但 F5 又回深色」。
根因：服务端 `settings.theme` 已落盘却从未被前端消费，前端只读 localStorage 且首屏要等 React effect 才应用；
`setTheme` 先写 localStorage 再 `applyTheme`，存储异常会跳过 DOM 更新；`themeBusy` 整组禁用吞掉连续点击；
主题状态在设置组件卸载重挂时又用陈旧 `state.settings.theme` 初始化。

**规则**：

- **服务端 `settings.theme` 是唯一持久化真源**：`server.ts` 的静态 HTML 响应注入 `window.__TF_INITIAL_THEME__`；
  `index.html` 内联脚本在首帧 CSS/React 前合并 服务端主题 → 本地缓存 → 系统偏好，同步设 `data-theme`/`colorScheme`/`theme-color`。
- **`theme.ts` 行为约定**：`setTheme` 先 `applyTheme`（同步改 DOM/colorScheme/meta）再 `try` 写 localStorage，
  写失败不得中断切换；`syncThemeFromServer` 在 `/api/state` 返回后同步 DOM+本地缓存；`watchThemeChange` 监听
  `storage`（跨标签）与 `matchMedia`（仅 system 生效）并返回清理函数；`currentTheme` 内存值兜底缓存不可写时的组件重挂。
- **`settings.tsx`**：初始值用 `getTheme()`（当前会话已同步值）而非陈旧 `state.settings.theme`；点击立即应用、
  用 `themeSeq` 请求序号丢弃过期响应、不整组 disable；失败提示如实说明「刷新后会恢复上次保存的外观」。
- **验收必须真机**：`UJ-07c` 覆盖点击 <200ms 生效、F5 保持、清空 localStorage 后 F5 从服务端恢复、
  `Storage.prototype.setItem` 抛错仍立即切换且 F5 由服务端恢复、首屏 HTML 已注入；契约 C-35 守卫。顺带修 `app` 首屏加载失败进入错误态+重试，不再永久「正在加载…」。

## 全站 UI 基线（2026-12-17，用户要求按技能与最佳实践全面梳理）

- **设计 token**：新增 `--border-control`（浅 `#7f8c9a` / 深 `#5c6b7e`，对面板 ≥3:1）并让 `tailwind.css --color-input` 指向它；
  输入/搜索/筛选/裸 `.input`/`.select-field` 统一 32px 高 / 8px 圆角 / 13px 字；遮罩统一 `var(--modal-backdrop)`；
  禁止在页面里手写硬编码浅色/ rgba。
- **基线按渲染结果验收（2026-12-17 二次审计打脸，已修复）**：类名写了/组件抽了不等于渲染统一——`.filter-bar select` 曾覆盖 `.select-field`，
  实测日志/消息/搭便车筛选下拉为 12px + `--line` 边框（白底 1.24:1），描边按钮浅色用 `border-border` 同样 1.24:1；
  `.trace-controls select`、TRAE 版本码输入（14px）也曾分叉。现统一：删覆盖规则、`SelectField` 显式挂 `.select-field`、描边按钮改
  `border-input`、`input,select,textarea` 去掉 `font` 简写改基础 13px/1.4、Input `text-[13px]`、TRAE 13px；按页 `getComputedStyle`
  校验 32px/8px/13px/`--border-control`（≥3:1），静态契约与指纹分组会漏掉被覆盖后的值。
- **焦点与命中区**：全局只保留一套 `focus-visible` 2px 焦点环（`box-shadow:none !important` 去掉 shadcn ring 双环）；
  checkbox/radio 16px + `accent-color`；小图标控件用 `::after` 把命中区扩到 ≥24/32px（视觉尺寸不变）；
  `@media (hover:none)` 常显排序/删除；`HelpTip` 用真实 `<button>`；`ModalHead` 关闭走 32px `IconButton`；
  `prefers-reduced-motion` 覆盖 Switch/Toggle/Button/Badge；侧栏折叠按钮/导航有 `aria-label`，
  提供 `.skip-link` + `main tabIndex=-1`；toast 用常驻 live region。移动端 44/16 规则见下一节。
- **页面反馈与安全**：`loadError` 时不再同时渲染空态；trace 列表/三道超时输入校验（清空不再 `Number('')=0`）；
  车道弹窗加载中可关闭、错误在弹窗内可重试；配置弹窗 diff 遮罩 `stopPropagation` 不冒泡关外层、回退加危险确认；
  `ModelPicker` 打开聚焦搜索框 + roving tabindex + 失败重试；`app` 首屏失败错误+重试。
- **验收固定项**：`npm run audit:fingerprint` 必须指纹候选 0 组 + 表格溢出/控件位置/搜索框/控件基线异常/文字垂直裁切全 0（且控件基线检查数 >0）；真机 1440/390 浅/深多页截图目检；`npm run check` + 单测 + 契约（C-34/C-35/C-36）+ 系统 + 定向用户旅程（UJ-07b/07c/28/29/21d/24）。

## 第二轮 UI 审计：交互态、移动端与布局兜底（2026-12-17，已实施）

用户要求再结合 `ui-ux-pro-max`、`web-design-guidelines`、`frontend-design` 与 Material 3 / Apple HIG / 主流 Web 开关实践梳理全站。
只读审计（f1aecd3）证实：指针光标、CSS 覆盖、移动导航、矮窗侧栏、触控尺寸、开关交互态都是「测试绿但屏幕不对」的同类问题；整改后契约 44/44、单测 463/463、系统 113/113，UJ-07b/07c/28/29 与审计基线 0 异常（380 控件）通过。

**规则**：

- **交互元素显式 pointer**：Tailwind v4 preflight 下 `<button>` 计算 cursor 是 `default`；`Button`/`Toggle`/`Switch`/select
  显式 `cursor-pointer`（禁用 `not-allowed`），过渡只列具体属性（禁 `transition-all`），真机逐页统计 computed cursor。
- **开关按交互控件验收**：除对比度外量尺寸/滑块/命中区/hover/按压。Material 3 为 52×32 + 16→24 滑块 + 48dp 目标 + 状态层，
  HIG 约 51×31/27 滑块 + 44pt，主流 Web 44×24；密集表格采用 `48×28` + 24px 滑块 + `::after` 62×50 命中区 + hover token +
  按压 `scale(1.05)`（旧 44×24 比例 1.83 偏细长、命中区高 38px），改规格同步 `ui/switch.tsx`/token/C-34/UJ-07b/28/文档。
- **横向导航让当前页可见**：≤900px `.nav` 是可横滚条，用 `navRef` 在切页/刷新时 `scrollTo({behavior:'auto'})` 居中
  `[aria-current="page"]`，并 `ResizeObserver` 观察 nav——纵向滚动条出现会改变 nav 宽度（实测 390px 刷新后右侧被裁 12px），
  `window.resize` 不会触发；只做平滑 rAF 滚动在后台/刷新场景不可靠。
- **矮视口不裁导航**：桌面 `.sidebar` 用 `overflow-y:auto`；实测 1440×560 时 `scrollHeight 808 > clientHeight 560`，旧 `overflow:hidden` 让「系统」分组不可达。
- **移动端触控与输入基线**：≤900px 主要按钮/导航/输入/下拉/摘要项最小高度 44px（图标控件最小宽度 44px；密集表格排序/展开/帮助保留 32px
  伪元素），单行 input/select/textarea 字号 16px（防 iOS 聚焦缩放）；`.filter-label`/`> select` 加 `min-width:0;max-width:100%`
  防止 16px 长选项把日志页撑出横向溢出；真机量 computed height/fontSize 与命中区。
- **可读性与动效**：`.page-head p` 限宽 `min(680px,100%)`；Button/Toggle/Badge 过渡只列属性并保留 reduced-motion；
  移动端横向滚动表格用 DataTable `scrollEdges` + `data-scroll-left/right` 内阴影提示（滚到最右后 left=true/right=null）。
- **验收补充**：1440×900、1440×560、390×844 三视口浅/深做 computed style + 矩形探针；静态契约正则必须用 `block()` 精确取 CSS 块（曾因跨块误命中 `.concept-note` 的 `max-width` 让变异测试假绿）；每项修复配静态契约 + 真机断言 + 变异测试并同步文档。

### 后续改进与容器响应式（2026-12-17 已实施）

- **未保存关闭拦截**：配置弹窗记录 opening 基线（models、mapping 用规范化键序比较、protocol），X/取消/Esc/遮罩统一走 `requestClose`；无改动/恢复初值直关，有改动弹嵌套确认（外层 `useModalFocus(true, confirming || discardOpen)` 暂停陷阱），保存/回退中禁止关闭，dirty 时 `beforeunload`。契约 C-37 + 真机 UJ-30。
- **窄屏响应式按容器宽度**：跟踪序列图用 `ResizeObserver` 观察 `host.clientWidth < 640` 切逐条消息卡片（行号/收发方/标签/端点按钮/内部模块展开 aria-expanded），桌面 SVG 分支保留；不要用 `window.matchMedia` 判断弹窗容器。真机 T-18（390px 无 SVG、无横溢、三类交互可点）。
- **全局焦点环会压过 SVG 自定义描边**：`.trace-seq-line-hit:focus-visible` 等 SVG 元素用 stroke 表示焦点时，需用更高优先级显式 `outline:none`，否则全局 `:focus-visible` 产生双框（T-15 回归）。
- **弹窗宽视图与 Escape 冲突**：面板级关闭监听要在 `wideExpanded` 时让出 Escape，否则一次 Esc 同时退宽视图并关掉弹窗（UJ-14a）。
- **旧用例漂移**：界面改版后旧用例选择器/期望会因结构变化失效（列表替代卡片、用量移到签到页、明细行只在实际可展开车道出现、列宽从最大值往下拖），先按当前 UI 校准断言，再判断是否本轮回归；跟踪 UX 部分用例依赖 4/6 行样本或真实上游，不把它当产品缺陷。

### 第三轮全站 UI：路由、移动端与语义收口（2026-12-18 已实施）

- **页面身份不能只存 localStorage**：用 hash `#/page` 作页面真源 + `history.pushState` + `popstate/hashchange`，保留 localStorage 首次兜底；切页同步 `document.title` 并把焦点移到 `h1`。注意：编程聚焦 h1 会触发全局 `:focus-visible` 焦点框（截图出现大蓝框），用 `.page-head h1:focus { outline:none }` 精确覆盖，且选择器不要含 `:focus-visible` 以免被静态契约的 `block(styles, ':focus-visible')` 误命中。
- **移动导航不要用超长横滚条**：≤900px 改用右侧抽屉（`.mobile-nav-toggle` aria-expanded/aria-controls、`.mobile-nav-scrim`、`.nav.mobile-open`，Esc/遮罩/切页关闭、body 滚动锁）。抽屉与遮罩都在 sticky sidebar 的 stacking context 里：控制层级要让 `.brand` 高于遮罩（`position:relative; z-index:36`，scrim 35，nav 80），否则菜单/关闭按钮被 scrim 盖住不可点。
- **响应式数据界面看关键操作是否在视口**：≤640px 用 `DataTable.mobileRender` 渲染卡片（模型/任务/日志/跟踪/接入），不要只给表格加横滚阴影；车道页窄屏默认卡片视图；日志筛选折叠 + 快捷时间范围。真机断言开关/主按钮 rect 落在 `innerWidth` 内。
- **表格吸顶与溢出**：`.data-table-wrap` 默认 `overflow: visible`，仅 `data-scroll-overflow='true'` 时才 `overflow-x:auto`；`.tall` 仍保留内部滚动。列宽手柄用 `::before` 扩大命中区时只能向左扩（`left:-11px; right:0`）——向右越出表格 8px 会撑大 wrap `scrollWidth`，模型表立刻多出横向滚动（UJ-21c 实测 1060>1052）。
- **不要用悬停定时器隐式写状态**：消息中心移除「悬停 2 秒自动已读」（鼠标扫过即改未读），改为按日期分组 + 显式「标记已读」；异步 Switch 请求期间 `disabled` 防连点；任务状态列在 Switch 旁显示「已启用/已停用」可见文字；模型 Switch aria-label 带模型名，避免 50 个同名开关。
- **新功能要同步所有测试层**：移除自动已读会同时打红契约 C-05、系统 E2E-77、C-38；移动卡片会让桌面 `table` 选择器在 390px 超时（跟踪 UX openTask 要兼容 `.dt-mobile-card`）；扩列宽命中区会打红 UJ-21c。改 UI 前先 grep 相关断言，改后同步并跑变异。

### 第四轮骨架屏与桌面移动预览（2026-12-18 已实施）

- **骨架屏不是多写字**：`Skeleton.tsx` 单一图元 + `LoadingState variant="skeleton"` 三种形状，装饰条必须 `aria-hidden`，外层保留 `role=status` 与可见文案；微光在 reduced-motion 下停止。真机用 CDP 网络延迟（不是正则）验证「先骨架、后数据、骨架消失」。
- **桌面测试移动端用同源 iframe**：CSS `@media (max-width:900px)` 无法被一个 class 可靠强制，`window.resizeTo` 在现代浏览器不可靠；用桌面侧栏按钮打开 375/390/430px 同源 iframe，让真实媒体查询生效，iframe 内切页与 localStorage/主题共享，父页状态不被带跑。切换按钮保留 `aria-pressed`/title，提供显式退出和 Esc；真实移动端隐藏入口避免套娃。
- **新功能同步测试层**：骨架和预览分别新增 C-39、UJ-32、UJ-33；变异测试确认去骨架条会让 UJ-32 变红、禁用切换按钮会让 UJ-33 变红。UJ-02a 这类旧用例若只依赖前序页面，补自身导航前置，避免定向复跑时假失败。

### 第五轮气泡双主题（2026-12-18 已实施）

- **反色不等于双主题**：`bg-foreground text-background` 只是把前景/背景对调（浅色深气泡、深色浅气泡），用户要求「支持深色与浅色两种主题」时应为浅/深各设 `--tooltip-bg/fg/border/shadow`，并让箭头跟随底色（`bg/fill: var(--tooltip-bg)`）；所有气泡共用 `ui/tooltip` 才能在单点生效。
- **顺手查未定义 token**：`.test-combo-panel` 的 `var(--border)` 并未在主题中定义（正确的是 `--border-control`），静态扫描 `var(--xxx)` 时应与主题 token 对照。真机取 `getComputedStyle` 验证气泡/箭头/边框/阴影和对比度，不要只看 class。

### 第六轮用量明细与到期提醒（2026-12-18 已实施）

- **字段有值先抓原始响应，别只看现有映射**：用户指出「TRAE 官方客户端能看完整信息」后，包一层 `fetch` 抓 `ide_user_ent_usage` 原始 JSON，发现 `entitlement_base_info.start_time` 就是获得时间（旧解析只读 `expire_time`）；WorkBuddy 原始账单也有 `CreateTime`/`CycleStartTime`/`CycleEndTime`。结论：字段为空先分三类——上游没给 / 有字段但没映射 / 展示口径不同（Qoder 明细来自本地领取记录），不能笼统说「获取不到」。
- **临期提醒唯一纯函数**：`collectExpiringCredits(details,{nowMs,warnDays,accountName})` 统一过滤 remaining>0、未过期、窗口内，签名 `expirySignature` 用于去重；设置 `creditExpiryWarnDays`（0=关闭）、任务类型 `expiry-check`，调度器写 `expiry` 消息，手动执行不写消息。
- **去重字段**：`ScheduledTask.lastExpirySignature` 同一批到期包只推送一次，临期包清空后签名删掉以便下次重新提醒；测试要覆盖临期/未临期/重复运行/手动/关闭/未连接账号。

### 第七轮 Qoder 用量官方化（2026-12-18 已实施）

- **“本系统”= 本网关，别把网关本地流水当成官方用量**：用户明确要求用量全部来自官方，官方取不到就留空；Qoder 明细改为官方 usage 额度包（`buildQoderUsageDetails`：套餐额度/资源包/专用资源包），本地 `claimRecordsFor` 只保留用于「今日已领」汇总（官方开放接口不提供当日已领汇总，但用户要求必须保留该指标）。
- **网页数据拿不到就说清楚**：Qoder 网页 Credits 记录接口 `/api/v1/me/quotas/big_model_credits/histories` 要 qoder.cn 登录 Cookie/CSRF，openapi token 调 `/sash/api/v1/me/quotas/...` 实测 404；不能拿本地记录伪装官方逐笔历史。官方 usage 的顶层 `expiresAt` 只映射给套餐额度，addOnQuota 无独立到期就留空，不臆造。
- **签到失败先查官方资格**：`yanbaoliang` 12-09~12-13 成功、12-14 起失败，官方 usage `userType=personal_standard`、campaigns 为空，说明体验/试用期结束，不是接口用错；`yanxiaoyu` 仍是 `personal_professional_trial` 正常领取。旧断言（E2E-76/79 要求 `claimRecordsFor` 生成明细）必须同步改为「明细官方 usage + todayEarned 保留」。

### 第八轮收口（A/C/B2/B4，2026-12-18 已实施）

- **覆盖率门禁按分支数算**：新增分支较多的函数（到期提醒/错误路径）会把 branches 拉到 95% 以下；补测要针对未覆盖分支（默认车道、失败文案、全失败、手动重试、删除任务停止重试、store 缺失账号分支），不要只加主路径。
- **原生 dialog 关闭别只靠 close 事件**：`doClose` 里 `el.close()` 后要立即 `onClose()`，否则某些时序下 close 事件不派发，留下“弹窗已关但组件仍挂载”的僵尸状态（UJ-35 序列复现）。
- **完整验证结果要如实归档**：`npm test` 通过；完整 `test:user` 60/64（上游 2 项 + 长跑 flaky 2 项隔离通过）；`test:channels` 2/6（Qoder 通过，OpenCode 免费额度/MiniMax 402/ TRAE 跳过）；`audit:fingerprint` 全 0。

## 悬停提示统一走一套浮层（2026-12-17，用户再次报障「老毛病又犯了」）

用户看到「无签到活动」悬停时弹出了不同风格的提示：新代码用了原生 `title`，而全站已有统一
`HintTip`（shadcn Portal Tooltip + `delay={0}`）。原生 `title` 风格由系统决定、约 1 秒延迟，
且 DataTable 的列级 `tip` 还会再渲染一层原生 `title`，形成双提示。只修一个点不够——后续复审又发现：

- 列表账号名/车道名/接入方式列同时挂了列级 `tip` 与 `HintTip`，用户名下 `name-cell` 祖先还挂
  `title="双击改名"`：祖先的 `title` 同样触发系统提示，不能只查触发元素自身的 `title`。
- 同页积分、来源图标、凭证异常标记、快速开始完成标准仍用原生 `title`，风格继续分叉；
  「双击账号名改名」只在列表可用，卡片没有入口。
- `HintTip`/`HelpTip`/`StatusBadge` 的触发器没有 `aria-describedby`，浮层没有 `role="tooltip"`/`id`：
  Base UI Tooltip 不会自动做这层关联，键盘聚焦视觉可见但读屏器听不到。
- 同日用户第三次报障「弹框提示文案为什么还是老旧风格？其他地方还有没有这种残留，请再全盘审查整改」：
  上次写进规范的「原生 `title` 保留给按钮短操作提示与纯截断全文兜底」例外，让执行/编辑图标按钮、
  `Button` 的 `title`、Switch、DataTable 单元格 `tip`、模型名/任务结果/日志详情截断、侧栏折叠导航、
  FilterSelect 清除、离线导出页复制按钮等仍是系统默认气泡——留例外就会被继续复制。
  根因是 `IconButton`/`Button`/`Switch` 把 `title` 原样透传成 DOM 属性，且 `DataTable` 的 `.cell-clip`
  与表头按钮直接写 `title=`；测试/审计脚本又用 `getAttribute('title')` 定位按钮，掩盖了残留。

**触发边界（2026-12-17 用户再报「定时任务，鼠标放到各个地方都会显示弹框文案，没必要啊，只有内容显示不全以及按钮(解释按钮功能)才需要」）**：

上一轮把 `DataTable` 所有 `Column.tip` 单元格与各截断文本无条件包成 `HintTip`，内容完整可见也弹气泡。规则：

- **只在两类场景弹气泡**：① 内容实际截断（`scrollWidth > clientWidth + 1`）；② 按钮/控件/显式帮助（解释功能）。
  给 `HintTip` 加 `onlyWhenOverflow`：`useTooltipA11y(canOpen)` 门禁 + 受控 `open`，未溢出不打开、不设
  `aria-describedby`；`DataTable` `.cell-clip`（`focusable={false} onlyWhenOverflow`）、任务结果、日志详情、
  模型名称/ID、连接 Agent 名、车道账号名都仅截断时显示；积分正常值与「已签到/未签到」仅在截断时显示。
- **普通未截断文本/图标不挂隐藏说明**：「不适用」、来源图标（保留 `role="img" aria-label`）、接入方式等改纯文本/图标；
  车道文档/筛选说明/版本码说明用显式 `HelpTip` 问号；截断宿主不再无条件 `cursor: help`。
- **保留触发**：`Button`/`IconButton`/`Switch`/行内编辑删除/折叠导航/`summary`/表头排序与全展开/筛选清除；
  显式 `HelpTip`；状态原因与详情（`无签到活动` 原因、`blocked-mark`、查询失败错误、模型 `StatusBadge` 测试详情、
  快速开始完成标准图标）。
- **验收**：新增真浏览器用例 `UJ-21d`：未截断单元格/普通文本/图标悬停必须无 `[data-slot="tooltip-content"]`；
  截断内容、按钮、Switch、显式问号只出现 1 个统一 Portal 气泡；契约 C-33/C-13/C-09b 锁 `onlyWhenOverflow` 结构；
  不要用「全量多包一层 HintTip」图省事——那是上一轮的真实回归源。

**规则**：

- 全站所有用户可见悬停提示统一 Portal 气泡（shadcn Tooltip，Portal + `delay={0}` + `role="tooltip"`）：
  内容/状态详情用 `HintTip` / `HelpTip` / `StatusBadge`；原生元素/裸按钮/`summary` 用 `TipTarget`；
  `Button` / `IconButton` / `Switch` 接管 `title` prop 渲染统一气泡，**绝不把 `title` 透传到 DOM**。
  组件 `title` prop（`DetailDialog`/`ModalHead` 等弹窗标题）不是 DOM `title`，可保留。
- `Button` 禁用时指针事件被屏蔽，提示改由外层 `.btn-tip-disabled`（`tabIndex=0` + `data-tip` +
  `aria-describedby`）承接悬停/聚焦，保证禁用原因可达；`Switch` 用 `TipTarget` 包裹；
  `HintTip` 增加 `focusable` 选项，表格单元格传 `false`（整表数百个单元格不增加无谓 Tab 停靠点）。
- `DataTable` 的 `Column.tip` 统一用 `HintTip` 渲染（不再输出 `.cell-clip[title]`），表头排序/全展开用
  `TipTarget`；单元格内已用 `HintTip` 或含按钮/开关/自建提示的列必须 `overflowTip: false` 并去掉列级 `tip`，
  否则叠加两层气泡；契约 C-09b 按列自动守卫。
- 宿主祖先链上也不得有 `title`；不要用祖先 `title` 承载双击等快捷提示，把说明合并进统一
  Tooltip 文案，并让同一操作在卡片/列表两个视图都可用。
- 浮层可访问性：`TooltipContent` 默认 `role="tooltip"`；`HintTip`/`HelpTip`/`StatusBadge`/`TipTarget`/`Button`
  共用 `useTooltipA11y()`（`frontend/components/ui/tooltip.tsx`，内部 `useId` + 开合状态）把触发器
  `aria-describedby` 指向浮层 `id`，不各写一份；`data-tip` 作为提示文本的稳定载荷供测试/审计读取。
- 验收固定动作：源码扫描不得再出现「小写原生标签带 `title=`」；真浏览器遍历全部页面扫描
  `[title]` 可见元素必须为 0；悬停/聚焦按钮、Switch、表格单元格、截断文本只出现一个
  `[data-slot="tooltip-content"]` Portal 气泡（不在 `.data-table-wrap` 内），computed 背景/文字色/字号/圆角
  与基线 HintTip 一致（背景 `rgb(232,238,242)` / 文字 `rgb(13,17,23)` / 12px / 8px）；禁用按钮从
  `.btn-tip-disabled` 悬停/聚焦出气泡；键盘聚焦 `aria-describedby === tooltip.id`；390/1024/1280/1440 无页面级
  横向溢出、窄屏气泡不越界、底部自动翻转；深/浅主题样式一致；离线导出页也不得用原生 `title`。
- 改提示后同步更新依赖 `getAttribute('title')` / `[title=...]` 的测试与审计脚本
  （改读 `data-tip` / `aria-label`，如 `tests/ui-fingerprint-audit.mjs`、`tests/e2e-user-journey.mjs`），
  否则脚本静默 0 命中产生假绿。
- 用户反馈锁成契约：`tests/e2e-design-contract.mjs` C-09b/C-12/C-13/C-15/**C-33** 与系统/用户旅程用例锁定；
  对「Button 透传 title / DataTable 回原生 title / 页面 span 回原生 title / Switch 回原生 title / 补列级 tip /
  去掉 aria-describedby / 去掉 role=tooltip」做变异测试确认都会红。

## 全站深度复审：逐页取证，不靠记忆（2026-12-17）

用户要求「针对所有页面和代码逻辑再做一次深度检查」。按页面/模块拆只读子代理并行审计
（模型+接入、车道+任务+日志、跟踪+配置、后端逻辑），再用真实浏览器全页多视口探针和源码逐条复核，
不要凭上一轮印象下结论。本轮抓到并已固化的高频根因：

**规则**：

- **筛选与批量动作同源**：分面计数和实际过滤共用同一个谓词；多值字段（如 capabilities）每个值分别计数，
  不能 `capabilities[0]`；确认框展示的数量/范围必须等于执行时真正取的集合（`filterModels(fresh ?? models).filter(enabled)`）。
- **加载中 / 失败 / 无数据三态分离**：`.catch(() => {})` 会把失败伪装成「暂无/还没有」；筛选无结果要给
  「清除筛选」入口，加载失败要给错误态与「重试」。真机点击后等待网络错误或空数据，而不是只看静态代码。
- **自建弹窗治理焦点与键盘**：`div.modal-backdrop` 弹窗统一 `useModalFocus`（打开聚焦首元素、Tab 循环、关闭回焦）
  + Escape + `aria-labelledby`；嵌套子弹窗用显式 `paused` 让外层暂停，禁止靠 DOM 兄弟节点探测互相让位
  （两边都发现对方 → 两边都放弃焦点陷阱）。加载中不要允许点背景中断请求。
- **行级反馈归属正确**：账号/任务 scope 的提示必须渲染在对应行（DataTable `renderRowExtra` / 卡片行内），
  不能堆在容器底部或只在某一个视图渲染；同一操作两视图都要有入口（如双击改名）。
- **空值/范围/枚举单一真源**：数字输入先 `trim()` 判空再 `Number()`（`Number('')===0` 会偷偷关闭提醒或设成常驻）；
  `input max` 与校验上限一致；保存中禁用按钮防连点；前端状态选项复用后端 `TEST_STATUS_LABELS` 等枚举；
  文案必须与实际行为一致（选模型只是保存选择，不写配置文件）。
- **代码逻辑硬底线**：
  - 状态文件损坏先备份现场（`.corrupt-<时间戳>`）并阻断加载，绝不静默 `return defaults()` 后用默认值覆盖原账号/Key；
  - `spawn` 子进程必须监听 `error`，否则路径错误会让整个 Node 进程崩溃；
  - 流式一旦已向下游输出内容或终态帧，禁止失败切换账号重发（重复/错序文本），并在 catch 记录 error；
  - 刷新令牌后每个提前返回分支都要回传新凭据（轮换制旧 refresh_token 已失效，丢一次就账号失效）；
  - 本机管理写接口校验 Origin/Host、限制 body 大小、非法 JSON 返回 400，避免跨站触发轮换 Key/改设置；
  - 错误分类正则用 `\btoken\b` 之类词边界，裸 `token` 会把 `max_tokens` 误判成凭据失效。
- **验收固定动作**：浏览器全页 1440/390 检查溢出/控制台错误/未命名按钮；针对改动页做真实点击/键盘/Esc/焦点/筛选/
  弹窗探针；`npm run check` + 单测 + 契约 + 系统；新增契约块（如 C-31）覆盖每条修复并做变异测试确认会红；
  测试数字同步所有文档与 `feedback/testing.md`。

## 签到报告与定时任务口径（2026-12-17）

签到/定时任务的问题几乎都来自「把文本当状态、把局部当整体」：

- **结构化状态**：任务结果（成功/半成功/失败）落盘 `lastResultStatus`，前端按状态渲染图标与颜色
  （`MessageCircleCheck` 绿 `--ok` / `MessageCircleExclamationPoint` 黄 `--warn` / `MessageCircleX` 红 `--danger`），
  不靠前端正则猜；旧数据缺字段时才保守兜底推断。
- **`inactive` 不是失败**：无签到活动 / 体验版不满足领取条件等「本就没有可领」的结果单独成状态，
  不计入 `failures`、不触发重试、任务整体判成功，但详情必须保留完整原因。
- **重试按账号合并**：同一任务多轮重试合并 outcomes，优先级 `claimed > already-claimed > inactive > failed`；
  首轮已领取的账号后续变成 already-claimed 时仍保留首次 `claimed` 与实际积分，不能让重试把成功历史抹成「今天已领过」。
- **逐账号标签统一**：报告里所有账号行（领取/已领/停用/无签到活动/失败）统一 `车道 / 账号`，不混用 `车道 / 账号` 与裸账号名；
  详情视图不要再重复渲染一份带内部 ID 的失败列表。
- **消息与日志同源**：用户可见的定时任务通知正文直接使用与日志同一份 `report.detailText`，
  重试耗尽只在末尾追加次数说明；禁止用「今日已领 N 个，失败 N 个」这类无法定位账号的统计句。
- **状态与启停合并为 Switch，未激活整行置灰**：未完成任务行用统一 `Switch`（`ariaLabel` 为
  `停用任务 <名>` / `启用任务 <名>`，气泡提示已启用/已停用），已完成任务仍显示只读 `Badge>已完成`；
  旧启停文字按钮移除。未激活（`enabled=false` 且未完成）整行通过 `rowClassName` 加 `task-row-inactive`，
  CSS 把 `td` / `td b` 文字置为 `var(--muted)`（真机取色：激活 `rgb(232,238,242)` vs 未激活 `rgb(154,171,181)`），
  开关本身仍可操作。用户原话：「状态与启停按钮改为 switch 按钮，来表达任务激活/未激活，未激活时整行文字加灰」。
- **操作列顺序与立即执行文案**：操作列固定为 编辑（`Pencil`）→ 立即执行（`Play`）→ 删除；执行按钮提示与
  `aria-label` 加「立即」前缀为 `立即执行任务 <名>`（执行中 `任务 <名> 正在执行`）。用户原话：「执行任务与编辑任务
  按钮交换位置，执行任务按钮弹框提示文案增加立即前缀」。
- **提示文案随气泡一起统一**：按钮气泡由 `Button` 的 `title` prop 统一渲染（见「悬停提示统一走一套浮层」），
  任何「弹框提示」都不再依赖原生 `title`，旧文案改动要同步气泡与 `aria-label`。
- 用户反馈锁成用例：纯函数单测覆盖 inactive / 重试合并 / 三态判定 / 摘要不含失败字样；契约 C-01b/C-15/C-32
  守卫 Switch、未激活行置灰类与颜色、编辑→立即执行顺序、`立即执行任务` 文案与三态图标；C-33 守卫全站零原生 title；
  UJ-23 真机点击 Switch 验证启用/停用与行置灰切换；变异测试确认改回去都会红；表格改动后真机量
  `wrap.clientWidth === scrollWidth` 确认 1440 不横溢。

## 重构与覆盖、数字口径同批交付（2026-12-11，审查抓到）

两件事都在「功能绿了」之后才暴露：

1. **抽公共函数当场补覆盖**：为消除重复映射抽出 `commonModelFields` / `laneModelView`，
   但只接了一半（一个函数零消费方），也没补单测。功能测试全绿，覆盖率 functions
   从 95.38% 掉到 94.61% 直接把门禁卡红。**重构引入的新函数必须与单测同一批次交付**，
   不能指望「逻辑和原来一样就不用测」——覆盖率门禁按函数计数，不是按行为等价放行。
2. **测试数字是文档不是装饰**：本轮加了断言却没同步 `AGENTS.md` / `feedback/testing.md`
   的通过数，三处口径互相矛盾（系统写 103/107，实测 110）。规则「数字变了要同步」写了
   也漏，直到独立审查才抓到。**每轮收尾真跑一遍，按实测数刷新所有文档口径**；
   最好把数字同步做成交付检查表的一格（已加入 AGENTS.md）。

**规则**：

- 抽出/新增函数 → 同一批次补纯函数单测覆盖正常 + 兜底分支，再报绿
- 新增/删除用例 → 同一批次刷新所有记录通过数的文档，以真跑结果为准，不照抄上一轮
- 这两条都归「独立审查该抓什么」：功能绿 ≠ 交付绿，覆盖率和文档一致性是交付的一部分

## 核心命题

根因不是不够仔细，是**我的验收对象是代码，用户的验收对象是屏幕**，中间隔一层却当成等价。四个机制：静态验证冒充用户可见、只查一个维度就宣布通过、自己出题自己判卷、改完不重走用户路径。

---

# 五阶段工作流

## 阶段 1：接到需求 → 先出方案，审核通过才编码

**用户反复强调**（2026-11/12 多次）：「方案疑似搞不定时先停下确认」「没搞定不要停，但不要自造方案」。

动作：

1. 读 `AGENTS.md` 与相关记忆，确认已知约束
2. **判断方案是否涉及不确定的技术路径**。若有，先真机实测或读源码取证，不拿猜测当结论
3. 写方案，必须包含：
   - 依据来自哪条技能指引 / 哪份官方文档 / 哪段源码（文件 + 行号）
   - 明确哪些**不做**
   - 用到的技能清单
4. **停下来等用户审核**。审核通过前不动代码

完成判据：用户明确说"可以开工"或给出修改意见并被采纳。

## 阶段 2：出方案 → 用技能审方案

**用户原话**：「你有寻求专家或技能帮你审核方案么？」

方案里必须写 `## 已用的专家/技能与审核结论`，逐条写明：技能名 → 它给出的关键约束 → 我如何采纳（或为何不采纳）。

按任务类型选技能（出处见「技能来源清单」）：

| 任务                         | 必调技能                                                                    | 它审什么                                       |
| ---------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------- |
| 新页面 / 视觉方向            | `frontend-design` + `ui-ux-pro-max --design-system`                         | 配色/字体/布局的系统化选择，避免 AI 味默认审美 |
| 交互 / 文案                  | `frontend-design`「More on writing in design」+ `ui-ux-pro-max --domain ux` | 主动语态、用户能懂的词、一句一事               |
| 平台类（小程序/云服务/发布） | 先 `search_and_install_skills` / `recommend-plugins`                        | 官方路径与门禁，不自己猜规范                   |
| 复刻类                       | 读规格 + 走读原版源码（可派 Explore 子代理只做取证）                        | 逐项对照表，不是「我觉得像」                   |

**没真调就不写这一节**。不许编造「已由 XX 技能审核」。

## 阶段 3：编码中 → 用技能审代码 + 不造轮子

**用户原话**：「代码阶段还要用 code-review 技能，这个才是更主流的」。

### 不造轮子的固定顺序（跳过前一步必须写明理由）

1. **本地**：查 `frontend/components/ui/` 是否已有对应组件
2. **shadcn MCP**（必用，工具在 `mcp__shadcn__*`）：
   ```
   search_items_in_registries({query, types:["ui"]})
   view_items_in_registries({items:["@shadcn/<name>"]})
   get_item_examples_from_registries({query:"<name>-demo"})
   get_add_command_for_items({items:[...]})
   ```
   本项目 `components.json` 的 `style` 是 `base-nova`，安装后核对生成文件的类名与主题变量是否一致
3. **社区 registry**：原生没有时用 MCP 搜，不凭记忆自己写
4. **最后才自建**：单一实现放 `frontend/components/ui/`，导出给所有调用点复用，汇报里写明为什么前三层不可用

反面案例（本项目真实发生）：手写 `Popover`（官方版自带避让与焦点管理）、自拼 `CheckInOutcome`、手写日期格式化（散落 13 处）、签到逻辑写 3 份——每一个后来都再修一次。

### 编码中的检查

- **逻辑重复**：用 `code-quality`（cognitedata/builder-skills）**Step 4**，配合计数扫描：
  ```bash
  grep -c "claimMinimaxDaily\|claimTraeDaily"  # 同一语义几处实现
  ```
  抽象前扫一次、抽象后再扫一次确认「只剩 1 处」。**修了一个入口不等于修完**（曾 scheduler 1 份 + server 2 份）
- **改默认值前**：grep「哪些调用方没有这个字段」。三态字段写 `typeof x === 'boolean' ? x : 默认`，靠 `=== true` 兜底会把未标注的全判到错误分支
- **异步取消**：必须 AbortController 真打断，不能只设标志位
- **indexOf**：找不到返回 -1，`slice(x, -1)` 会静默取错范围，切片前断言 `> 0`

## 阶段 4：编码后 → 技能评审 + 真机取证

**用户原话**：「修改完代码时或之后，你让负责审美的技能或专家上线评审呀，不要总让我指出这些低级问题」。

### 一次并行加载全部评审技能（不要一个一个装）

| 评审维度            | 技能                                     | 出处                                                    |
| ------------------- | ---------------------------------------- | ------------------------------------------------------- |
| 审美方向            | `frontend-design` + `ui-ux-pro-max`      | anthropics/skills；nextlevelbuilder/ui-ux-pro-max-skill |
| Web 最佳实践 / a11y | `web-design-guidelines`                  | vercel-labs/agent-skills                                |
| 代码质量            | `code-quality` Step 4                    | cognitedata/builder-skills                              |
| 代码评审            | `code-review` 双轴法（Standards + Spec） | mattpocock/skills                                       |
| 文档                | `clouduser-doc-gen`                      | 技能市场 v1.2.1                                         |

`enterprise-ui-optimizer`（市场 v1.0.0）**仅参考**——本项目面向个人用户，不是 B 端，它的「台账/风控/Ant Design」口径不适用。

### 真机取证（技能看不出来的，靠量）

改完 UI 必须自己先截图看，然后量：

| 指标           | 怎么量                                                           | 合格标准       |
| -------------- | ---------------------------------------------------------------- | -------------- |
| 表宽 vs 容宽   | `table.getBoundingClientRect().width` vs `wrap.clientWidth`      | 溢出 ≤ 2px     |
| 列宽 vs 内容宽 | `th` 宽 vs `scrollWidth`                                         | 不截断主要信息 |
| 控件文字裁切   | `内容区高 = 控件高 − 上下padding − 边框` vs `line-height`        | 内容区 ≥ 行高  |
| 元素位置       | DOM 归属（`actions.contains(btn)`），不读 JSX 顺序、不用像素间距 | 关联操作同组   |

**表格列宽**：参考 Material React Table 的 `grow` 语义（`Column.grow?: number`，容器有富余时按权重扩张）。踩过的坑：`table-layout: fixed` 需要显式表宽，只写 layout 不写 `width` 时 Chrome 仍按内容算宽（实测 colgroup 1142px、渲染 1375px，溢出 233px）。

### 常见真坑与对策

- **CSS 覆盖**：改组件类不一定生效，`.filter-bar select { padding:7px 10px }` 这类更高优先级规则会盖回去 → 改完真机复测
- **样式契约**：组件抽了但定位样式绑在调用方 `className` 上，换调用方就失效（搜索框翻车 3 次）→ 结构样式写在组件自己的类上
- **类名冲突**：`.model-actions` 曾被工具栏和表格操作列同时用 → 新类名先 grep 全仓
- **宽视图**：卡片 `position: fixed` 后 `host.clientWidth` 不变，要用 `wrap.clientWidth`
- **报超时**：先读进程日志，常见真因是 ECONNREFUSED 而非超时值小
- **界面编号 ≠ 内部 ID**（2026-12-15 用户两次纠正）：跟踪页展开内部模块后，界面行号含内部转发占位行，和抓包内部 ID（`m-xx`）/折叠态消息序号不是一套编号。引用「消息 N / 第 N 行」前先打开界面核对实际渲染的行号与标签（截图或读 DOM），不能拿内部 ID 当界面编号。
- **占位符先查实现**：抓包/界面出现 `[SSE stream]` 这类占位符时，先读生成它的代码；若只是实现时省掉采集，就直接补齐并真机验证，不要只解释原因。

## 阶段 5：收尾 → 变异测试 + 刷新

### 把用户反馈锁成会红的用例

用户指一个问题时先问：**哪条自动化检查本该拦住它？** 没有就补。补完做变异测试：

1. 改坏 → build → restart → **确认变红**
2. 还原 → build → restart → **确认变绿**
3. 没变红先查「是不是根本没执行」（宿主侧加日志，不要在浏览器上下文里加）

**变异必须在同一构建产物上跑**，否则浏览器跑的是旧代码，会得出「检查无效」的假结论。

### 禁止用正则断言用户可见行为

真实翻车：`assert.match(源码, /defaultDraft\(type: TaskType = 'check-in'/)` 通过，但调用点仍传别的值，功能是坏的。正则只证明「字符写进去了」。

- 正则只用于「必须是单一实现」这类结构约束，且用计数
- 用户看到什么 / 运行时发生什么 → 纯函数单测直接调用，或真浏览器取几何/样式/文本

### 审计脚本自身要防假绿

选择器指向已删除类名时会静默 0 命中却报「0 处问题」。改类名/组件名后立刻 grep 审计脚本；审计里的选择器必须有「至少命中 1 个」的兜底。

### 刷新与汇报

- **提交后复盘**：每次代码提交完成后先自问「本轮有没有值得沉淀的经验/方法/教训？」有就更新 AGENTS/技能/记忆；判据是「同类问题下次还会不会犯」。没有也要确认「本轮无需刷新」。复盘结论必须实际落到技能/AGENTS/记忆文件并重读核对，不能只在回复里口述「已沉淀」
- **知识文件的维护原则**：入口文件（AGENTS.md / MEMORY.md / SKILL.md）只放索引和硬规则，细节拆到主题文件/附件，用指针关联。用户级 MEMORY ≤ 4000 字符、项目级 ≤ 3000。刷新前用 `writing-for-agents` 审结构、用 `skill-creator` 校验格式；压缩记忆用「移动+留指针」代替就地删除
- **压缩记忆前必须 grep 所有历史会话目录**的「用户强调/明确要求」，逐条确认没被删（12-09 实际丢过 6 条）
- 追加当日日志（日志是流水账，**不保证被重读**，所以硬规则要放 AGENTS.md / 本技能，不能只写日志）
- **汇报必须同步输出方法论**（用户 2026-12-05 明确要求，「方案/代码输出结果报告同步输出方法论」）：

```
## 方法论
- 思考：关键权衡、为什么选这条路、排除了什么及原因
- 方法：用了什么具体方法（计数扫描 / 变异测试 / 真机量指标 / 读源码取证 / 逐项对照表…）
- 技能：实际调用了哪些技能审方案/审代码/审界面，各自的约束和我的采纳情况
```

用户原话要求的是三件事一起交付：**做了哪些思考、采用了哪些方法、用了哪些技能评审**。
只报「参与评审的技能」是不够的——那只是三分之一。
没有真实调用就写「未调用 + 风险点」，**不许编造「已由 XX 技能审核」**。

---

# 技能来源清单（实查 2026-12-07）

来源判定顺序：`~/.agents/.skill-lock.json` → 技能目录下 `_skillhub_meta.json` / `_knot_meta.json` → 都没有则**来源不明，禁止引用**。

| 技能                                            | 来源                                   | 类型           |
| ----------------------------------------------- | -------------------------------------- | -------------- |
| `frontend-design` / `frontend-design-anthropic` | `anthropics/skills`                    | GitHub         |
| `ui-ux-pro-max`                                 | `nextlevelbuilder/ui-ux-pro-max-skill` | GitHub         |
| `web-design-guidelines`                         | `vercel-labs/agent-skills`             | GitHub         |
| `code-quality`                                  | `cognitedata/builder-skills`           | GitHub         |
| `code-review` / `writing-for-agents`            | `mattpocock/skills`                    | GitHub         |
| `shadcn`                                        | shadcn 官方文档包                      | 官方           |
| `clouduser-doc-gen`                             | 技能市场 v1.2.1                        | 市场           |
| `enterprise-ui-optimizer`                       | 技能市场 v1.0.0                        | 市场（仅参考） |

**自动安装**（用到但未装时）：

1. GitHub: `npx skills add <owner>/<repo> --skill <name> -g -y` → `cp -R ~/.agents/skills/<name> ~/.workbuddy/skills/`。当轮可能不被识别，直接读 SKILL.md 执行
2. 市场：`search_and_install_skills`
3. 平台能力：`recommend-plugins` / `search_plugins`
4. 装不上如实说「不可用」+ 风险，**禁止编造审核**

---

# 写 agent 消费文档的规范

参考 `writing-for-agents`（mattpocock/skills）与 WorkBuddy `skill-creator`：

- **上下文指针**：description 和 AGENTS.md 里指向文档的那行都是指针。措辞决定触发可靠性，每个分支一个触发词
- **两层负载**：常用的进「永远加载」区，细节推到 `references/` 由指针按需拉取
- **渐进披露**：每个分支都需要的 inline，只有部分分支才用到的推到指针后面
- **单一真源**：一个意思只放一处
- **正向表述**：禁止式措辞会把被禁行为拉进上下文，优先写该做什么
- **技能格式**：`SKILL.md` + YAML frontmatter（`name` + `description` 必填、第三人称、`agent_created: true`）
