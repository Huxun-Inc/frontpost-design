# 组件系统

## 基础原则

- 卡片用于重复内容项，页面区域不要堆叠成卡片套卡片。
- 操作按钮尽量图标优先，关键 CTA 才使用文字按钮。
- 组件状态必须支持推荐反馈：默认、已读、已收藏、不感兴趣、推荐解释。
- 移动端重手势，桌面端重快捷操作和多栏效率。
- 所有组件必须支持暗黑模式、长文本、多语言和 RTL。

## 交互状态矩阵

每个可交互组件都必须显式实现下列状态，不允许“只用 hover 表达”。产品对应类型定义见 `frontpost/frontend/shared/component-states.ts:1`。

| 状态 | 触发 | 视觉规格 | 语义 |
| --- | --- | --- | --- |
| `idle` | 默认 | 边框 `--line`，背景 `--surface` | 可操作 |
| `hover` | 指针进入 | 边框升到 `--brand-line`，`translateY(-1px)`，160ms | 可操作 |
| `focused` | 键盘聚焦 | 2px 品牌墨色焦点环 + 2px offset，禁止移除 outline | 可操作 |
| `pressed` | 按下 | `filter: brightness(.965)` 或 `--opacity-pressed` 叠加 | 可操作 |
| `disabled` | 不可用 | `opacity: .45`，`cursor: not-allowed`，去掉阴影与位移 | 不可操作 |
| `loading` | 异步进行 | 内容 `opacity: 0` + 16px 内联 spinner，`cursor: wait`，宽度不变 | 不可操作 |
| `success` | 完成 | `--status-ok-ink` 文本 + `--status-ok-soft` 底，配 `role="status"` | 可操作 |
| `error` | 失败 | `--status-down-ink` 文本 + `--status-down-soft` 底，配 `aria-live="assertive"` | 可操作（可重试） |

命名约定：DOM 用 `is-*` 与 `aria-*` 双轨，例如 `is-loading` + `aria-busy="true"`、`is-selected` + `aria-pressed="true"`、`is-active` + `aria-current="page"`。不要只靠 `is-*` 传达状态给辅助技术。

## 按钮

- 变体：`primary`（`--brand-fill` + `--on-brand`）、`secondary`（`--surface` + `--line`）、`ghost`（透明 + `--ink-muted`）。
- 最小高度 44px（`--control-min-height`），主按钮圆角 `radius-lg`，次按钮 `radius-md`。
- 加载态复用同一组件，不新增“加载按钮”样式。
- 责任分离：禁用表示不可用，加载表示正在处理，二者视觉不得混用。

## 加载与骨架

产品用真实容器渲染骨架，避免布局跳动（`frontpost/frontend/web/src/components/loading-layouts.css:1-20`，结构定义在 `frontpost/frontend/shared/loading-skeletons.json`）。

- `--skeleton-fill` = `color-mix(in srgb, var(--surface-muted) 80%, var(--line))`，不要用固定灰。
- 文本行按 `1lh` 行高占位，块的圆角与真实控件一致（按钮 12px、输入 12px、头像 50%）。
- shimmer 只在容器内移动，3.4s 循环；`prefers-reduced-motion` 下只保留静态色块。
- 骨架只画“缺失内容”，页面容器、排版与响应式规则必须复用真实样式。
- 加载超过一屏时优先骨架，而非全局 spinner。

## 响应式断点

见 [四端适配](platform-adaptation.md#web)：600 / 760 / 900 / 1120 / 1200。组件不得自带私有断点；AI 工作区的 1100 / 780 属于页面级局部覆盖。

## App Shell

### Mobile

- 顶部：日期 / 标题 / 刷新。
- 主体：论文卡片信息流或详情。
- 底部：Home、Data、Saved、Listen、Settings。
- 浮层：反馈、筛选、听读队列。

### Desktop / Web

- 左侧：频道、关键词、作者、收藏夹。
- 中间：feed 或阅读列表。
- 右侧：摘要、推荐理由、相关论文、趋势。
- 顶部：搜索、同步、账户和模式切换。

## Paper Card

用途：帮助用户快速决定“读、不读、收藏、看更多类似”。

字段：

- 排名或推荐强度。
- 来源领域，如 `ArXiv: AI`、`Nature`。
- 标题。
- 一句话 plain language 摘要。
- 作者或机构，可在长按/hover 时展开。
- 标签。
- 收藏图标。
- 推荐理由，可选。

状态：

- `default`：普通推荐。
- `hot`：今日重点，允许更强标题和蓝色编号。
- `read`：降低对比度但保留入口。
- `saved`：书签/星标高亮。
- `muted`：用户选择不感兴趣后收起。

多语言要求：

- 标题容器允许 2 到 3 行，不能固定死高度。
- 阿拉伯语下内容右对齐，收藏按钮移到左侧。
- 来源、arXiv 分类、作者名保持原文，不强行翻译。
- 推荐理由可以本地化，但必须短。

## Key Finding Card

用途：详情页第一块理解锚点。

规范：

- 使用浅蓝或浅灰底，不使用大面积高饱和色。
- 标题短，正文 2 到 4 行。
- 可以带一个灯泡、靶心或指南针类图标。
- 保持可信口吻，不做夸张营销文案。

## Plain English List

用途：把论文转成可扫读结论。

规范：

- 每条用蓝色小圆点或细线起始。
- 加粗每条的结论短语，后接解释。
- 一屏内优先 3 到 5 条。
- 长解释进入展开态。

## Feedback Controls

必须支持：

- 收藏。
- 不感兴趣。
- 更多类似。
- 关注关键词。
- 标记已读。
- 分享。

移动端：

- 主反馈用手势和底部 sheet。
- 长按卡片打开反馈菜单。

桌面端：

- hover 时露出快捷反馈。
- 支持键盘：`S` 收藏，`J/K` 上下篇，`M` 更多类似，`X` 不感兴趣。

## Data Dashboard

用途：给用户掌控感，而不是做后台报表。

模块：

- 今日论文数。
- 预计阅读时间。
- 关键词热度。
- 作者活跃度。
- 本周兴趣变化。
- 已收藏未读。

视觉：

- 数字要大，但每屏只强调 1 到 2 个关键数字。
- 图表轻量，优先条形、趋势线、排行榜。
- 不做复杂 BI 风格。

## Listen Player

用途：把论文从阅读任务变成陪伴式消费。

组件：

- 迷你播放器。
- 当前论文标题。
- 章节进度：摘要、关键发现、plain English、方法、局限。
- 倍速。
- 下一篇。

体验：

- 从列表和详情都能一键听。
- 切出 App 后保持上下文。
- 听完后给出收藏或更多类似。

## AI Research Copilot

用途：让用户围绕论文提问、搜索更多论文、组织证据和生成分析产物。

核心区域：

- Context Panel：当前论文、比较论文、用户加入的材料。
- Chat Panel：用户问题、AI 回答、引用和追问入口。
- Evidence Panel：证据链、相关论文和下一步动作。
- Analysis Queue：长任务状态，如对比表、主题图谱、阅读路线。

状态：

- `idle`：等待提问，展示建议 prompt。
- `searching`：正在检索更多论文，展示检索意图和可取消操作。
- `answering`：生成回答，citation 占位先出现，减少等待焦虑。
- `queued`：长任务进入队列，用户可继续刷 feed。
- `verified`：回答已有足够引用支撑。
- `needs-review`：回答包含模型推断或证据不足，需要明显标注。

视觉：

- 可使用玻璃拟态表达智能浮层，但正文和 citation 必须保持高对比。
- 不要把所有内容都做成透明卡片；阅读密集区优先清晰。
- 暗黑模式下玻璃面板要更实，避免灰雾感。

多语言要求：

- 阿拉伯语下用户气泡和 AI 气泡镜像。
- citation 编号、DOI、arXiv、会议名保持原文。
- 输入框、快捷 prompt 和动作按钮必须本地化。

### 工作区布局（已上线）

产品采用三栏工作区，尺寸来自实际实现（`frontpost/frontend/web/src/style.css:69-78`）：

- 左：会话栏 `210px`（`--ai-rail`）。
- 中：主线程 `minmax(0, 760px)`（`--reading-max` 同宽）。
- 右：证据面板 `286px`（`--ai-evidence`）。
- 容器上限 `1600px`，两栏之间用 `--line-soft` 分隔，不用卡片包裹。

折叠规则：≤1100px 收起会话栏，≤780px 退化为单栏并隐藏证据面板。折叠是布局变化，不是隐藏功能：会话与证据都必须能从抽屉重新进入。

底部输入层是悬浮的：`--surface` 94% 不透明 + `backdrop-filter: blur(12px)` + `radius-xl`，下方对话仍可辨认。该组件是 `prefers-reduced-transparency` 的主要降级对象。

## 播客 Dock

把阅读任务转成陪伴式消费的常驻播放器。

- 结构：封面/波形 + 标题 + 章节进度 + 倍速 + 展开。展开为面板（280ms），收起为条状。
- 进度使用 `--signal-track` 轨道 + `--signal-fill` 填充，与阅读进度环同一套语义色。
- 字幕高亮使用当前词高亮，颜色为 `color-mix(in srgb, var(--brand) 24%, transparent)`，文本色不变，保证可读。
- 音频播放不应引发布局位移：占位高度在加载前确定。
- 无障碍：播放/暂停按钮有可访问名称，进度条为原生 `input[type=range]` 或带 `aria-valuenow`。

## 阅读进度环

- 44×44 环，`stroke-width 2.4`，轨道 `--signal-track`，进度 `--signal-fill`，线性推进不做补间。
- 达标时播放一次短动画（300ms），`prefers-reduced-motion` 下直接切到达成态。
- 环是辅助信息，不能作为唯一的进度表达，旁边必须有可读文本或可访问名称。

## 状态热力图

- 行高固定，左侧标签列 `172px`，右侧按日期铺格子。
- 格子颜色只用 `--status-ok / --status-warn / --status-down` 的 `-soft` 与主色，不引入新色。
- 必须有图例与数值 tooltip；纯色块无法被读屏识别。
- 窄屏（≤600）退化为按周聚合的条形，而不是压缩格子。

## 公告条

- 高度 42px，底色 `color-mix(in srgb, var(--brand-soft) 58%, var(--paper))`，下边框用 `--accent` 与 `--line` 混合。
- 只承载一条信息 + 一个动作；可关闭，关闭状态不写死，按会话记忆。
- 文字使用 `--font-small-size`，不得用大写锁定或负字距。

## 命令面板

- 触发器在页头居中，宽度 `min(46vw, 640px)`，`radius-md`，40px 高；窄屏收为图标按钮。
- 打开后焦点进入输入框，`Esc` 关闭，方向键选择，`Enter` 执行；结果分组并支持最近使用。
- 触发的状态反馈使用 `role="status"` + `aria-live="polite"`。
- 不得依赖 hover：所有动作都能通过键盘完成。

## 编辑质量卡片

- 用于提示内容质量与来源可信度，底色 `--notice`，边框 `--line`，圆角 `radius-lg`。
- 只出现一次可关闭，不做循环弹出；文案保持克制，不使用营销感叹句。
- 与状态色区分：质量提示用暖色 `--notice`，系统状态用 `--status-*`。
