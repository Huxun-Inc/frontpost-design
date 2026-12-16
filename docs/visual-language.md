# 视觉语言

## 品牌关键词

- Editorial
- Fresh
- Intelligent
- Calm
- Addictive in a healthy way

## 色彩

主色是深青（`#264653`），不是亮蓝。纸白、石墨、深青加少量状态色，避免“学术蓝铺满屏幕”的观感。完整取值见 `tokens/design-tokens.json` 的 `color.light` / `color.dark`，CSS 变量见 `tokens/tokens.css`。

角色划分（与产品端命名一致）：

- `brand-fill`：实心品牌控件背景（产品 `--brand`）。
- `brand-ink`：品牌色文字与图标（产品 `--brand-text`）。亮色模式两者同为 `#264653`；暗色模式 `brand-fill` 仍是 `#264653`，`brand-ink` 提亮为 `#A8C4C8`。
- `signal-fill / signal-ink / signal-track`：引用角标、进度环、计量条的小面积信号色。亮色 `#264653`，暗色 `#5D98A5`，轨道 `#E3EBE9` / `#27313B`。
- `accent`：品牌青的浅色延伸（`#A8DDDC` / 暗色 `#7FA6AA`），只做点缀与高亮底。
- `status-ok / status-warn / status-down`：状态三件套，各自带 `-soft` 底与 `-ink` 字色。成功只用于同步、完成、正向状态；警示色只用于提醒和异常，不用于品牌。
- `notice`：暖提示底（`#FFF9E8` / 暗色 `#1E1B16`）。

主题强调色（设置 → 主题色）共三档，只有品牌锚点换色，页面表面保持中性：`frontpost`（默认深青）、`lagoon`（`#47736F`）、`ochre`（`#876522`）。暗色模式下由 `design-tokens.json` 的 `color.accentThemes.*.dark` 重算 `brand-ink` 与 `signal-fill`，不得直接复用亮色值。

## 暗色模式

- 底色是石墨中性 `#111318`，不是纯黑，也不是深青。深青只作品牌点缀，不做页面环境色。
- 表面梯度：`paper #111318 → paper-warm #1A1D23 → surface #17191F → surface-muted #1C1F26 → hover #23262E → active #2A2E37`。
- 正文 `#F4F5F3`，次级 `#D2D5D2`，弱化 `#7A7A7A`，最弱 `#5C6067`。
- 层级靠边框与明度差建立，`--shadow-*` 在暗色下加深，不用高饱和色块抢层级。

## 字体

采用**双声部**字体模型（详见 [设计哲学](design-philosophy.md)）：

- UI 声部：`--font-ui` = Noto Sans SC / Noto Sans Arabic / 系统无衬线。用于全部控件、正文、数据、状态。
- 编辑声部：`--font-editorial` = Newsreader / Noto Serif SC / Noto Naskh Arabic / Georgia。用于说明型文档、阅读页标题、营销与封面展示。
- 数字：使用 UI 字体，保证 dashboard 清楚。
- 阿拉伯语必须同时具备 sans 与 serif 两套字体栈，不得让阿语回退到系统默认字体。

字号层级（`design-tokens.json` → `typeScale`，单位 px）：

| 档位 | 字号 | 行高 | 字重 | 用途 |
| --- | ---: | ---: | ---: | --- |
| `displayUi` | 42 | 1.1 | 500 | AI 空态、向导等产品内大标题，字距 -0.035em |
| `displayEditorial` | clamp(34, 4.5vw, 58) | 1.1 | 600 | 营销、封面、文档主标题，字距 -0.02em |
| `headline` | 28 | 1.3 | 700 | 页面区块标题 |
| `title1` | 20 | 1.35 | 700 | 卡片主标题 |
| `title2` | 18 | 1.4 | 600 | 次级标题 |
| `body` | 15 | 1.6 | 400 | 正文 |
| `bodySmall` | 14 | 1.55 | 400 | 列表副文本 |
| `caption` | 12 | 1.5 | 500 | 元信息 |
| `micro` | 11 | 1.4 | 500 | 角标、法务 |
| `badge` | 10 | 1.4 | 700 | 计数与徽标，字距 0.04em |

原则：

- 大标题可以有内容 App 的冲击力，但不要有期刊封面的距离感。
- **字距**：仅展示级标题允许负字距（-0.02em 至 -0.042em）；正文、控件、数据一律 0。
- **字号三档**：`small / medium / large` 同时影响 display/headline/title/body/caption 五级（产品设置 → 字号）。
- 列表正文必须高可读；正文行高不得低于 1.45。
- 按钮和导航不使用 serif；9px 及以下不得用于正文或控件标签。

## 圆角规范

圆角是 FrontPost Design 亲和力的核心来源。柔和、连续的曲线对冲学术内容的严肃感，让研究信息的消费体验更轻盈、更友好。

- **亲和力优先：** 使用柔和曲线建立亲和、灵动、不尖锐的产品性格。所有带圆角的界面统一采用连续曲率，避免圆弧与直边在转角处突然相接。
- **层级对应：** 元素越突出、越可交互，圆角越大；容器类元素圆角适中，形成清晰的视觉层次。
- **尺寸沿用现有 token：** `radius-xs` 6px、`radius-sm` 8px、`radius-md` 12px、`radius-lg` 16px、`radius-xl` 20px、`radius-2xl` 24px；胶囊使用 `radius-pill`，圆形元素保持圆形语义。
- **连续曲率实现：** Web 使用 `corner-shape: superellipse(1.45)`；iOS 原生视图使用 `borderCurve: continuous`。不支持该能力的平台沿用相同尺寸，以平台圆角近似。

- **主按钮：** `1rem` · `radius-lg`
- **次按钮：** `0.75rem` · `radius-md`
- **Tab 标签：** `radius-pill` · 胶囊形

卡片阴影保持轻柔，主要通过边框与留白建立层级。列表卡片高度稳定，每张卡只承载一个主要判断任务。

## 图标

图标应承担功能，不做装饰堆砌。

常用：

- Home
- FileText
- Star / Bookmark
- Headphones
- Settings
- Refresh
- Search
- More
- ChevronRight
- Sparkles 用于推荐解释，但要少用。

## 动效

动效原则：

- 服务节奏，不炫技。
- 收藏、下一篇、刷新、sheet 展开必须有反馈。
- 信息流滚动保持稳定，不做大幅视差。
- 详情切换可以轻微横向过渡。

推荐时长（与产品 `--motion-*` 一致）：

- 点击反馈（`--motion-duration-feedback`）：160ms。
- 页面/面板进入（`--motion-duration-page`）：240ms。
- 侧栏与底部 sheet（`--motion-duration-panel`）：280ms。
- 图片揭示（`--motion-duration-image`）：420ms。
- 骨架屏循环：3400ms。
- 刷新状态：不低于 400ms，避免闪烁。

所有动效必须有静态终态：`prefers-reduced-motion: reduce` 时关闭位移、闪烁与视差，但不得隐藏信息。细节见 [缓动规范](motion-easing.md)。

下一章：[缓动规范](motion-easing.md)
