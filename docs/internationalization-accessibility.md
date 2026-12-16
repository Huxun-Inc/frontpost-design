# 暗黑模式、多语言与 RTL 规范

## 设计目标

暗黑模式、多语言和 RTL 从一开始就作为基础布局能力构建，避免以后期皮肤的方式补齐。前沿邮报要支持用户在不同语言、不同阅读方向和不同光照环境下保持同样舒服的阅读节奏。

## 暗黑模式

原则（与产品 `frontpost/frontend/web/src/style.css:351-395` 一致）：

- 底色是石墨中性 `#111318`，不是纯黑，也不是深青；深青只作品牌点缀。
- 表面梯度：`paper #111318 → paper-warm #1A1D23 → surface #17191F → surface-muted #1C1F26 → hover #23262E → active #2A2E37`。
- 卡片层级通过边框、轻阴影和明度差表达，不依赖高饱和色块。
- 品牌色分角色：填充仍是 `#264653`，可读墨色提亮为 `#A8C4C8`，小面积信号色用 `#5D98A5`。
- 阴影在暗色下加深（`--shadow-md` 使用 70% 黑），不要沿用亮色阴影。
- 论文正文区域优先保证对比度，不追求炫酷。

三档主题色在暗色下必须重算，不得直接复用亮色值：`lagoon` → `brand-ink #A8D1C8`、`signal-fill #79B3A9`；`ochre` → `brand-ink #E2C17B`、`signal-fill #E2C17B`。

必须覆盖：

- 页面背景。
- 卡片、输入框、底部导航。
- 关键发现高亮卡。
- 标签 chip。
- 收藏/更多类似等反馈按钮。
- 图表和数据面板。
- 玻璃浮层：暗色下要更实（提高不透明度），避免灰雾感。

## 多语言

内容分层要支持不同文本长度：

- 中文通常较短，英文标题较长，阿拉伯语可能需要更高行高。
- 卡片标题最多显示 2 到 3 行，超出进入详情。
- 按钮文案要预留 30% 到 50% 扩展宽度。
- 不把固定像素高度写死在长文本容器上。
- 使用语义键值管理文案，不在组件内硬编码。
- 阿拉伯语必须同时加载 sans（`Noto Sans Arabic`）与 serif（`Noto Naskh Arabic`）两套字体栈，否则会回退到系统字体，破坏编辑声部的一致性。

推荐语言键：

- `home.dailyBriefing`
- `paper.recommendationReason`
- `paper.keyFinding`
- `paper.plainEnglish`
- `feedback.notInterested`
- `feedback.moreLikeThis`
- `auth.continueWithApple`
- `onboarding.importKeywords`

## 阿拉伯语与 RTL

阿拉伯语界面必须设置：

```html
<html lang="ar" dir="rtl">
```

布局规则：

- 导航从右到左排列。
- 卡片主要内容从右侧开始。
- 收藏按钮移动到卡片左侧边缘。
- 返回箭头、下一篇箭头等方向性图标需要镜像。
- 非方向性图标，如星标、刷新、耳机，不需要镜像。
- 数字、英文论文名、arXiv 分类在阿语文本中要保持可读。
- 内容方向与界面方向可能不一致（例如中文界面里的英文论文标题），需要局部锁定 `direction`。

### 实现契约（强制）

产品已把 RTL 作为一等能力实现（`style.css` 中 50 条 `[dir="rtl"]` 规则、690 处逻辑属性声明），设计系统与设计站必须遵循同一套写法：

1. **一律使用逻辑属性**：`padding-inline`、`margin-inline`、`inset-inline-start/end`、`border-inline-end`、`text-align: start/end`。禁止用 `left/right` 表达语义方向。
2. **只在必要处写 `[dir="rtl"]` 覆盖**：仅用于物理方向无法表达的情况，例如图标镜像、`translateX` 位移翻转、图表坐标轴。
3. **方向性位移集中管理**：产品把镜像位移收敛为变量（`--fp-inline-center-shift` 等，`style.css:278-283,339-346`），组件不得各自硬编码正负值。
4. **`dir` 必须由语言驱动**：切换语言时同时更新 `lang` 与 `dir`（设计站由 `assets/app.js` 处理）。

```css
/* 推荐：逻辑属性直接生效 */
.paper-card { padding-inline: 16px; }
.save-button { inset-inline-start: 12px; }

/* 仅当必须翻转物理位移时才用方向覆盖 */
[dir="rtl"] .chevron-forward { transform: scaleX(-1); }
[dir="rtl"] .rail-label { transform: translateX(50%); }
```

## 混排

论文产品天然包含多语言混排：

- 英文标题。
- 中文或阿拉伯语解释。
- arXiv 分类。
- 数字、日期、公式。
- 作者名和机构名。

规范：

- 不强行翻译论文标题，除非用户明确选择翻译。
- 来源、作者、DOI、arXiv ID 保持原文。
- Plain English / 白话解释 / Arabic summary 可以本地化。
- 标签可以同时保留英文原始术语和本地化解释。
- 混排段落的字体族要包含对应脚本的字体（CJK / Arabic / Latin），不得只声明一种。

## 可访问性

基础要求：

- 所有交互控件可键盘聚焦。
- 收藏、播放、切换主题等图标按钮必须有可访问名称。
- 文本对比度达到 WCAG AA。
- 动效尊重 `prefers-reduced-motion`；玻璃材质尊重 `prefers-reduced-transparency`。
- 语言切换要更新 `lang` 和 `dir`。
- 表单错误提示需要关联到输入框。

具体规格（Token 化，勿再发明）：

| 项 | 规格 | Token |
| --- | --- | --- |
| 焦点环 | 2px 实线品牌墨色，offset 2px | `--focus-ring-width` / `--focus-ring-offset` / `--brand-ink` |
| 禁用态 | 不透明度 0.45，保留可读标签 | `--opacity-disabled` |
| 按压遮罩 | 亮度 0.965 或 0.38 透明度叠加 | `--opacity-pressed` |
| 触控目标 | 不小于 44×44 | `--touch-target` |
| 跳转链接 | 聚焦时出现，位于页面最前 | — |
| 异步反馈 | `role="status"` + `aria-live="polite"`；错误用 `assertive` | — |

禁用与加载的区别必须清楚：禁用是“不可用”，加载是“正在处理”。加载态使用内联 spinner 并保留原宽度，禁止用禁用样式冒充加载。

## 检查清单

- 中文、英文、阿拉伯语都不会撑破卡片。
- RTL 下收藏按钮、导航、箭头方向正确。
- 暗黑模式下品牌墨色与正文对比足够。
- 长英文标题不会覆盖摘要。
- 表单、chip、反馈按钮在所有语言下都可点击且不换行崩坏。
- 键盘 Tab 顺序与视觉顺序一致；焦点环在任何背景上都可见。
- 减少动效/减少透明时信息不丢失。
