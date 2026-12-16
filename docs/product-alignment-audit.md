# 产品实现对齐审计（frontpost dev × frontpost-design master）

审计基准：以 `frontpost` 仓库 `frontend/` 的实现为准，逐项对照 `frontpost-design` 的 `tokens/design-tokens.json`、`assets/styles.css`、`docs/`、`brand/` 与 `demo` 页面。
判定只用代码与规范原文，不引入主观感受。每条差异都给出产品侧与设计侧的文件与行号。

> 记法：`frontpost/...` 指产品主仓库路径，其余路径指设计仓库。

## 0. 结论摘要

1. **Token 层事实上已经断链**：`tokens/design-tokens.json` 没有被站点任何代码引用（`assets/app.js`、`docs.html` 中均无引用），站点样式全部手写在 `assets/styles.css`，因此 JSON 与站点取值长期不同步（例：JSON `color.ink` = `#1F3238`，站点 `--ink` = `#1A1A1A`）。
2. **字体模型落后最多**：产品已落地“双声部”字体系统（UI 用 Noto Sans SC，编辑/文档/阅读标题用 Newsreader + Noto Serif SC + Noto Naskh Arabic），设计规范仍明文禁止 serif 大标题与负字距。
3. **暗色模式语义冲突**：产品暗色保持 `--brand: #264653` 作为填充色，另设 `--brand-text: #a8c4c8` 作可读墨色；设计侧把 `--brand` 直接换成亮青 `#A8DDDC`，导致“同 Token 名、不同语义”。
4. **产品已有、设计侧完全缺失**：主题色三档（frontpost/lagoon/ochre）、状态色 `status-ok/warn/down` 三件套、层级 z-index 体系、骨架屏、组件交互状态矩阵、RTL 逻辑属性实践、`prefers-reduced-transparency`。
5. **断点三处互相冲突**：产品 600/760/900/1120/1200，Token 480/768/1024/1280，`docs/platform-adaptation.md` 360–767/768–1023/1024–1439/1440+，站点 CSS 480/640/768/1024/1100。
6. 设计站自身 0 条 `[dir="rtl"]` 规则、0 个逻辑属性（`padding-inline` 等），却在 `docs/internationalization-accessibility.md` 承诺 RTL 支持。

## 1. 颜色与语义色

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 1.1 | 主文本墨色不同：产品 `#1f3238`，设计站 `#1A1A1A` | `frontpost/frontend/web/src/style.css:292` | `assets/styles.css:54`；`tokens/design-tokens.json:9` | Token 与站点统一为 `#1F3238` |
| 1.2 | 暗色 `brand` 语义冲突：产品 `--brand #264653`（填充）+ `--brand-text #a8c4c8`（墨色）；设计暗色 `--brand #A8DDDC` 兼作填充与文字 | `style.css:370-373`；注释 `style.css:371-375` | `assets/styles.css:239`；`docs/internationalization-accessibility.md:14` | 引入 `brand.fill / brand.ink / brand.press / brand.soft / brand.line` 角色，站点 `--brand` 绑定 ink，`--brand-fill` 绑定 fill |
| 1.3 | 缺少小面积信号色三件套：产品 `--signal-fill / --signal-ink / --signal-track` 专供引用角标、环、进度轨 | `style.css:302-304`、`style.css:376-378` | 全文缺失 | Token 新增 `signal.*` |
| 1.4 | 缺少主题强调色三档：`data-accent="lagoon"`、`data-accent="ochre"` 与默认 frontpost，含暗色重算 | `style.css:412-470`；`components/settings-panel.tsx:41-45` | `tokens/design-tokens.json` 无 accent；站点无 `data-accent` | Token 新增 `color.accentThemes`，规范补三档取值与选择器 |
| 1.5 | 语义状态色不一致：产品 `--status-ok #2f9e6e`（含 `-high/-soft/-ink`）、`--status-warn-ink #8a6817`、`--status-down-ink #94452f`；设计 `--success #6F7B52`、`--warning #B97824`、`--danger #B75D46` | `style.css:313-320`、暗色 `style.css:384-391` | `assets/styles.css:75-82`；`design-tokens.json:25-32` | 以产品命名为准，保留旧名作别名 |
| 1.6 | 暗色表面梯度整体偏移：产品 `paper #111318 / paper-warm #1a1d23 / surface #17191f / surface-muted #1c1f26 / hover #23262e / active #2a2e37`；设计为 `#111318 / #151820 / #1A1D24 / #22262E / #2A2F38 / #333842` | `style.css:351-366` | `assets/styles.css:210-215`；`design-tokens.json` 无暗色 | Token 增 `mode.dark`，站点取值对齐 |
| 1.7 | 暗色文本层级偏灰：产品 `ink #f4f5f3 / ink-soft #d2d5d2 / ink-faint #5c6067`；设计 `#E8E8E8 / #BDBDBD / #555555` | `style.css:362-365` | `assets/styles.css:230-233` | 对齐产品值 |
| 1.8 | 分隔线模型不同：产品 `--line #EDEDEA`（实色）、`--line-strong #D7D8D4`；设计为半透明 `rgba(38,70,83,.18)` | `style.css:296-298` | `assets/styles.css:59-61`（原始行号） | 站点以 `--line` 承担 border 级别 → 绑定产品 `--line-strong`；产品 hairline 保留为 `--line-hairline` 与 `--line-soft` |
| 1.9 | 暖提示色命名不同：产品 `--notice #fff9e8 / 暗 #1e1b16`；设计 `--warm-note / --warm-note-strong` | `style.css:310`、`style.css:392` | `assets/styles.css:69-70` | Token 增加 `color.notice`，旧名保留别名 |
| 1.10 | 主题色元信息过期：设计站 `theme-color` 暗色写 `#17282E`，产品暗色纸张是 `#111318` | — | `index.html:8`、`docs.html:8` | 改为 `#111318` |

## 2. 字体与字号层级

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 2.1 | **双声部字体**：产品存在排版契约——高频 UI 区强制 sans（`Noto Sans SC` + `Noto Sans Arabic`），说明型文档与阅读页标题使用 `Newsreader, Noto Serif SC, Noto Naskh Arabic` | `style.css:3741-3752`（契约与 `!important` 规则） | `docs/design-philosophy.md:54,64,67,68`、`docs/visual-language.md:24` 明文禁止 serif 大标题 | 规范改为“双声部”模型，明确 serif 只用于文档/阅读/营销展示，控件与数据禁止 |
| 2.2 | 产品实际大量使用 serif 展示字：77 处 `Newsreader`（首页导语、章节标题、订阅页、页脚品牌、榜单序号） | `style.css:747,1212,1571,1573,1588,1630,1654,1705,1711,1736,1812,...`；字体加载 `index.html:271` | `tokens/design-tokens.json:58-63` 仅 Noto Sans SC | Token 增加 `font.editorial` 与 `font.ui` 双栈 |
| 2.3 | 负字距被实际采用且分级：`-.02em / -.025em / -.03em / -.035em / -.042em` | `style.css:747,1212,1588,1736,1812,97,164` | `docs/visual-language.md:37` “不使用负字距” | 改为“展示级标题允许 -0.02~-0.042em，正文/控件 0” |
| 2.4 | 展示字重不是 800：产品 serif 展示用 540/560/600，AI 空态用 500；设计 Token `display.weight = 800` | `style.css:747（540）,1812（560）,1588（600）,97（500）` | `design-tokens.json:81-85`；`assets/styles.css:142` | Token 拆分 `displayUi` / `displayEditorial` 权重 |
| 2.5 | 展示字号是流体：产品用 `clamp(36px,5vw,58px)`、`clamp(34px,4.5vw,58px)`、`clamp(26px,2.5vw,36px)`；设计只有固定 48px | `style.css:97,747,1588,1812` | `design-tokens.json:80-85` | Token 增 `min/vw/max` 三元组 |
| 2.6 | 字号刻度错位：产品 `--font-title-size: 20px`、`--font-small-size: 13px`、`display 42px`；设计 `title1 22px`、`bodySmall 14px`、`display 48px` | `style.css:326-330` | `design-tokens.json:91-110`；`assets/styles.css:148-162` | 对齐产品 42/28/20/15/13 |
| 2.7 | 产品存在 9/10/11.5/12.5px 半像素与超小字号（角标、法务、榜单），设计最小档为 11px `micro` | `style.css`（`font-size:9px` ×12、`10px` ×70、`11.5px` ×5、`12.5px` ×4） | `design-tokens.json:116-120`；`assets/styles.css:168-170` | 新增 `micro2 = 10px`，并把 9px 标为禁止项 |
| 2.8 | 阿拉伯语字体栈缺失：产品加载并指定 `Noto Sans Arabic` / `Noto Naskh Arabic`；设计站只加载 `Noto Sans SC` | `frontpost/frontend/web/index.html:271`；`style.css:3743-3752` | `index.html:13`；`design-tokens.json:57-79` | Token 字体栈补阿拉伯语，页面补字体加载 |
| 2.9 | 产品引用了未定义的 `var(--font-display)` / `var(--font-sans)`（仅 2 处命中，实际回退到继承字体） | `style.css:97,164` | — | 产品侧缺陷，记入遗留项；设计 Token 需显式提供这两个变量名 |

## 3. 间距 / 圆角 / 阴影

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 3.1 | 间距未 Token 化：产品无 spacing 自定义属性，全部字面量（`gap: 9px`、`padding: 13px` 等）；设计有 4–64 的 9 档 | 全文件 `style.css`（如 `:100,:121,:167`） | `design-tokens.json:46-56`；`assets/styles.css:96-104` | 保留设计侧刻度作为唯一参考，标注“产品以字面量实现、尚未变量化” |
| 3.2 | 圆角 Token 缺 2xl 之外的实现依据：产品 Tailwind 主题只暴露 sm/md/lg/xl，24px 只用字面量 | `style.css:26-29,30`；`style.css:153（24px）` | `design-tokens.json:36-44` | 保留 2xl 作为规范扩展，并在 `radius` 注明产品实现状态 |
| 3.3 | `radius-xs = 6px` 产品无对应 token（仅骨架屏 4/6px 字面量） | `frontend/web/src/components/loading-layouts.css:8,10` | `design-tokens.json:37` | 保留并注明用途边界 |
| 3.4 | 阴影 xs 色相不同：产品 `rgb(0 0 0 / 3%)` 纯黑；设计 `rgba(38,70,83,0.04)` 墨青 | `style.css:322` | `assets/styles.css:106` | 对齐产品；lg/xl 标为设计侧扩展 |
| 3.5 | 产品多一层专用于浮层/页头的阴影 `--shadow-header`，设计无 | `style.css:325` | 缺失 | Token 新增 `shadow.header` |
| 3.6 | 产品暗色阴影强于设计：`sm 0 2px 8px -2px rgb(0 0 0/50%)`、`md 0 12px 30px -12px rgb(0 0 0/70%)` | `style.css:393-394` | `assets/styles.css:258-262` | 对齐产品暗色阴影 |

## 4. 组件状态

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 4.1 | 产品有显式交互状态类型：`idle/hover/focused/pressed/disabled/loading/success/error` | `frontpost/frontend/shared/component-states.ts:1` | `docs/component-system.md:42-48` 只覆盖卡片内容态（default/hot/read/saved/muted） | 规范新增“交互状态矩阵” |
| 4.2 | 加载态是统一契约：`.fp-button.is-loading` + 内置 16px spinner、文字 `opacity:0`、`cursor:wait` | `style.css:474-493` | 缺失 | 规范与 demo 补 loading 态 |
| 4.3 | 禁用态不透明度 `0.45`、文案链接 `0.45`、表单控件 `aria-disabled` | `style.css:706`、`style.css:489` | 缺失 | Token 增 `opacity.disabled = 0.45` |
| 4.4 | 焦点环统一为 `2px brand + offset 2px`，全站 198 处 `:focus-visible` | `style.css:56` | `docs/internationalization-accessibility.md:97-102` 仅原则描述，无规格值 | 规范补具体规格 |
| 4.5 | 骨架屏体系：真实容器 + `--skeleton-fill` + shimmer，`prefers-reduced-motion` 关闭 | `components/loading-layouts.css:1-20`；`frontpost/frontend/shared/loading-skeletons.json` | 缺失 | 新增规范章节与可交互 demo |
| 4.6 | 按钮变体：primary/secondary/ghost，最小高度 44，hover `translateY(-1px)` | `style.css:701-710` | `docs/component-system.md` 无规格值 | 规范补尺寸与状态 |
| 4.7 | 产品用 `data-*`/`is-*` 双轨状态：`is-selected`、`is-active`、`aria-pressed`、`aria-busy` | `components/primitives.tsx:35,52`；`style.css:123,169` | 缺失 | 规范补充状态命名约定 |

## 5. 暗色模式

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 5.1 | 产品三态实现：`system` / `light` / `dark`，未显式设置时用 `prefers-color-scheme` 兜底 | `style.css:269-270,351`、`style.css:397-408`；`components/settings-panel.tsx:40` | `assets/styles.css:207,288` 有对应实现，但 Token JSON 无暗色建模 | JSON 增 `mode.dark` |
| 5.2 | 产品暗色显式声明“石墨中性，深青只作品牌点缀，不作为页面环境色” | `style.css:352-354` | `docs/internationalization-accessibility.md:11-14` 仅说“近墨黑深灰”“蓝色提高明度” | 规范改写为石墨中性 + 品牌点缀 |
| 5.3 | 产品为暗色重算软色：`brand-soft rgb(38 70 83/26%)`、`brand-line rgb(38 70 83/68%)`；设计 `rgba(168,221,220,.14/.28)` | `style.css:369,380` | `assets/styles.css:241-242` | 对齐 |
| 5.4 | 移动端暗色 surface 与 Web 不一致：`#1A1D23` vs `#17191f`，`inversePrimary` 用 `brand` | `frontpost/frontend/mobile/src/theme.ts:68-78` | — | 记入遗留项，Token 以 Web 为准并标注移动端差异 |

## 6. 响应式断点

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 6.1 | 产品实际断点：760（86 处）、900（17 处）、600（16 处）、1120、1200，AI 工作区另用 780/1100 | `style.css:138`（760）、`style.css:2256`（900）、`style.css:2689`（600）、`style.css:1064`（1120）、`style.css:11621`（1200）、`style.css:246`（780）、`style.css:242`（1100） | `design-tokens.json:136-141` 为 480/768/1024/1280 | Token 改为 600/760/900/1120/1200 |
| 6.2 | 文档断点与 Token 又不同：文档写 360–767 / 768–1023 / 1024–1439 / 1440+ | — | `docs/platform-adaptation.md:28-32` | 文档与 Token 一并改为产品区间 |
| 6.3 | 设计站自身断点第三次偏离：480/640/768/1024/1100 | — | `assets/styles.css`（`@media` 分布：640×2、768、480、1024、1100） | 站点样式改为 Token 断点，保留既有最大宽度容器 |
| 6.4 | 产品容器宽 `1180px`，设计站 `1120px` | `style.css:331`；`components/primitives.tsx:5` | `assets/styles.css:137` | Token 明确 `container.max = 1180`，站点容器保留 1120 并在文档说明差异 |

## 7. 动效

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 7.1 | 时长刻度不同：产品 `feedback 160ms / page 240ms / panel 280ms`；Token JSON `fast 120 / normal 200 / slow 320` | `style.css:334-336`、`style.css:32-34`（Tailwind `@theme`） | `design-tokens.json:122-127`；`docs/motion-easing.md:10-13` | Token 统一为 160/240/280，保留 120/320 作别名说明 |
| 7.2 | 缓动不同：产品 `cubic-bezier(.22,1,.36,1)`；Token JSON `easeOut = cubic-bezier(0.16,1,0.3,1)` | `style.css:333`、`style.css:31` | `design-tokens.json:126-127` | 主缓动改为 `.22,1,.36,1`；`.16,1,.3,1` 作为入场缓动（产品 `Reveal` 使用） |
| 7.3 | 图片揭示是独立动效：420ms + `cubic-bezier(0.42,0,1,0.42)` + 12px 模糊 + 1.035 缩放 | `frontpost/frontend/shared/image-reveal.ts:1-5`；`components/smart-image.tsx:28-32` | 缺失 | Token 增 `motion.imageReveal` |
| 7.4 | 骨架 shimmer：3.4s `cubic-bezier(.42,0,.58,1)` 无限循环 | `components/loading-layouts.css:5-6` | 缺失 | Token 增 `motion.skeleton` |
| 7.5 | 降级覆盖度差距：产品 44 处 `prefers-reduced-motion`，含逐组件 disable；另有 `prefers-reduced-transparency` | `style.css`（44 处）；`style.css:8255-8258` | `assets/styles.css:3988` 仅 1 处 | 站点补降级；Token 增加降级约定 |
| 7.6 | 产品内部存在未被引用的动效常量（`motionDurations = 120/200/320`），与已上线 CSS 不一致 | `frontpost/frontend/shared/component-states.ts:7`（全仓 0 处引用） | — | 记入遗留项：以 CSS 实际值为准 |

## 8. RTL 与多语言

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 8.1 | 产品 RTL 是一等能力：50 条 `[dir="rtl"]` 规则 + 690 处逻辑属性；并集中定义镜像位移变量 | `style.css:62-66`、`style.css:339-346`、全文件 `padding-inline`/`inset-inline` | `assets/styles.css` 0 条 RTL 规则、0 个逻辑属性 | 站点改造为逻辑属性并补 RTL 规则 |
| 8.2 | 文档承诺 RTL 布局规则，但站点无法验证 | — | `docs/internationalization-accessibility.md:63-74` | 规范补“实现契约”，站点提供 RTL 预览入口 |
| 8.3 | 语言覆盖不同：产品 25 种语言；设计站仅 zh/en/ar | 产品 `frontend/web/src/locales/` | `locales/{zh,en,ar}`；`index.html:46-49` | 记录差异；设计站维持三语作为回归样本 |
| 8.4 | 产品的 RTL 语义变量（`--fp-inline-center-shift` 等）没有对应 Token | `style.css:278-283,339-346` | 缺失 | 规范记录为“方向性位移”约定 |

## 9. 无障碍

| # | 差异 | 产品侧出处 | 设计侧出处 | 处置 |
|---|---|---|---|---|
| 9.1 | 产品有 skip link（固定定位、聚焦出现），设计站有 `.skip-link` 但无细节规格 | `style.css:596-597` | `assets/styles.css` `.skip-link` | 保留，规范补规格 |
| 9.2 | 产品统一 `:focus-visible` 轮廓；设计站缺少统一焦点样式基线 | `style.css:56` | `assets/styles.css`（分散定义） | 站点补统一基线 |
| 9.3 | 两者都缺 `prefers-contrast`；产品有 `forced-colors` 0 处 | 0 处 | 0 处 | 记入遗留项 |
| 9.4 | 产品大量 `aria-live`/`role="status"` 反馈 | `components/command-bar.tsx`（3 处）、`components/primitives.tsx:24` 等 | `docs/internationalization-accessibility.md:97-102` 仅原则 | 规范补 live region 约定 |

## 10. 产品已有、设计站缺失的视觉能力（需要补齐的“产品超前”项）

| 能力 | 产品侧出处 | 设计侧状态 |
|---|---|---|
| 三栏 AI 工作区（210 / 760 / 286 网格，1100/780 两档折叠） | `style.css:69-78`、`style.css:242-263` | 仅 `docs/component-system.md:137-167` 概念描述 |
| 底部悬浮输入层（玻璃、`backdrop-filter`、降透明降级） | `style.css:209`；`style.css:8255` | 无规格、无 demo |
| 播客 dock/轨道与字幕高亮 | `components/podcast-dock.tsx`、`components/podcast-player-controls.css` | 仅概念描述 |
| 阅读进度环（`--signal-track` / `--signal-fill`） | `style.css:1482-1489` | 缺失 |
| 状态热力图 | `style.css:6563-6567` | 缺失 |
| 命令面板触发器 + 快捷键 | `style.css:2393-2399`；`components/command-bar.tsx` | `docs.html` 有 Command Bar demo，规范无快捷键表 |
| 编辑质量卡片 / 公告条 / 每日升级提示 | `style.css:9803-9822`、`style.css:613-615`、`components/daily-upgrade-prompt.css` | 缺失 |
| 品牌星形组件（含动效） | `components/brand-star.tsx` | `brand/` 仅静态 SVG |
| 字体缩放三档（small/medium/large，同步改 5 个层级） | `style.css:348-349`；`components/settings-panel.tsx:67` | 站点有同类实现（`assets/styles.css:174-205`），Token 未建模 |

## 11. 设计侧超前、无需回退的项

- 间距 9 档刻度（4–64）：产品以字面量实现，但取值分布与之吻合，保留为唯一参考。
- `radius-2xl = 24px`：产品仅在个别浮层用字面量 24px，规范保留。
- 玻璃/新拟态辅助 Token（`--glass-*`、`--neu-*`）：产品只用 `backdrop-filter`，未形成 Token，属设计侧扩展。
- `zIndex` 语义别名（base/sticky/overlay/modal/toast）与产品层级数值并不冲突，本次改为在产品 `layer` 体系上叠加语义别名（`--layer-header/menu/popover/backdrop/dialog/notice/system`）。

## 12. 仍未覆盖 / 建议后续推进

1. **Token 生成链**：本次建立 `tokens/tokens.css` 作为唯一 CSS 入口，但仍无构建步骤；建议加一个校验脚本（比较 JSON 与 CSS 计算值）进 CI。
2. **产品侧变量缺失**：`var(--font-display)` / `var(--font-sans)` 未定义（`style.css:97,164`），需产品修复后才可完全对齐。
3. **移动端与 Web 暗色 surface 漂移**（`mobile/src/theme.ts:70-78`）：需要在移动端引入同一套 `mode.dark`。
4. **`prefers-contrast` 与 `forced-colors`** 两端都未实现。
5. **25 种语言**的 RTL/长文本回归样本仍只有阿语一种。
6. **图表与数据可视化**（热力图之外的图表、趋势线）尚无 Token 与规格。

## 附录：本次落地清单

| 文件 | 变更 |
| --- | --- |
| `tokens/design-tokens.json` | 升级为 2.0.0：`color.light/dark/accentThemes`、`radius`、`space`、`font`（双声部）、`typeScale`（含三档字号）、`motion`、`shadow.light/dark`、`breakpoint`、`layout`、`layer`、`opacity`、`focus`、`state` |
| `tokens/tokens.css` | 新增：由 JSON 派生的唯一 CSS Token 层，含明/暗、三主题强调色、字号三档 |
| `assets/styles.css` | 删除三处重复的手写 Token 声明，改为 `@import` Token 层；主按钮改用 `--brand-fill/--on-brand`；修复未定义的 `--shadow-soft`；导航链接禁止折行 |
| `assets/visual-extensions.css` | 新增：视觉扩展套件的组合样式（封面 / 亮点模块 / 首屏 / 动效 / 规范表）与降级 |
| `visual-extensions.html` | 新增：可交互视觉扩展 demo 页（比例、明暗底、安全区、状态切换、动效重播） |
| `docs/design-philosophy.md` | 字体态度改为双声部模型，明确 serif 的允许范围 |
| `docs/visual-language.md` | 重写色彩（品牌角色、信号色、状态色、三档强调色、暗色）、字体与字号层级、负字距规则、动效时长 |
| `docs/motion-easing.md` | 时长与曲线改为产品实际值，补图片揭示、骨架 shimmer、降级契约 |
| `docs/component-system.md` | 新增交互状态矩阵、按钮规格、加载与骨架、响应式约束；补 AI 工作区布局、播客 dock、阅读进度环、状态热力图、公告条、命令面板、编辑质量卡片 |
| `docs/platform-adaptation.md` | Web 断点改为 600/760/900/1120/1200 与容器 1180 |
| `docs/internationalization-accessibility.md` | 暗色改为石墨中性 + 品牌点缀；新增 RTL 实现契约与焦点/禁用/触控规格表 |
| `docs.html` | 墨色层级与产品值对齐，新增状态色分组，导航与侧栏接入视觉扩展 |
| `index.html` | 导航新增视觉扩展入口；`theme-color` 暗色改为 `#111318` |
| `README.md` | 目录结构补 `tokens/tokens.css`、`visual-extensions.html`、审计文档与页面能力 |
| `locales/{zh,en,ar}/common.json` | 新增 68 个键（导航 + 视觉扩展页），补 `docs.textActionsTitle` 的英文缺项 |
