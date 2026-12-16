# 插画资产清单（精选版）

> 上一版（163 槽位 / 1232 个变体）已全部作废，见 [freefall-reference-audit.md](freefall-reference-audit.md) §2 的审计结论。
> 本文件只记录**保留上线**的 8 张，以及撤下清单与原因。资产目录：[../illustrations/curated/](../illustrations/curated/)。
> 语言：仅英文（`en`）。中文 / 繁中 / 阿语变体冻结不再生成；页面侧 `alt` 由现有 i18n 承担。

## 1. 保留的 8 张（明暗各一份，共 16 个文件）

| # | 资产（`illustrations/curated/`） | 页面 | 解释什么 | 借鉴 freefall 的具体做法（证据） |
| --- | --- | --- | --- | --- |
| 1 | `fp-help-getting-started-{light,dark}.svg` 1200×600 | `/help/getting-started` | 来源 + 关注点 → 规划 → 一期简报；以及"你随时可以改"的退路 | 错位卡片网格、珊瑚折线箭头、行内灰标签、全图仅一块深色命令行（`howit-arrows.png`、`howit-card.png`） |
| 2 | `fp-help-rss-{light,dark}.svg` 1200×600 | `/help/rss` | 一个私有地址被粘进阅读器，成为一列条目 | 左文右产品窗、点线轨迹落到具体一行、浮起胶囊按钮（`hero-trail.png`） |
| 3 | `fp-help-languages-{light,dark}.svg` 1200×600 | `/help/languages` | 界面语言、内容语言、方向是三个独立设置 | 三栏同构、同一份设置窗口、每次只高亮一行（`modes-stage.png`） |
| 4 | `fp-help-reading-levels-{light,dark}.svg` 1200×600 | `/help/reading-levels` | 同一段结论的四种深浅，信息量随档位增加 | 一行等宽状态卡 + 卡片内的短句（`states-card.png`） |
| 5 | `fp-help-mcp-{light,dark}.svg` 1200×600 | `/help/mcp` | 助手能读三条、不能写不能删，以及各自意味着什么 | 表格 + 珊瑚描边抬升卡 + 绿色对勾胶囊 + 一行禁用（`compare-column.png`） |
| 6 | `fp-help-email-delivery-{light,dark}.svg` 1200×600 | `/help/email-delivery` | 选定时间后，简报落进同一个收件箱 | 产品窗切片 + 单行高亮 + 时间胶囊（`full-hero-light.png`） |
| 7 | `fp-usecase-flow-{light,dark}.svg` 1200×675 | `/use-cases/*#flow` | 一条工作流的四步，以及随时可以回到提问 | 折线箭头、底部回流虚线、压线标签、深色规划块（`full-how-it-works.png`） |
| 8 | `fp-about-{light,dark}.svg` 1200×600 | `/about` | 每周数百篇与每周五篇之间的落差 | 珊瑚大数字 + 灰色小注 + 跨空白的点线（`howit-stat.png`、`hero-trail.png`） |

### 统一规格

- 画布：1200×600（16:9 的参考改为 2:1，用于网页横幅）与 1200×675（流程页，严格 16:9）。
- 颜色：`#0B0B0C` 墨、`#6E6B66` 灰、`#8A857E` 弱灰、`#E7E4DF` 发丝线、`#EC5B2A` 珊瑚（唯一强调色）、`#3FA37A` 对勾绿。
- 暗色：纸底 `#100F0E`、卡面 `#1A1917`、发丝 `#2A2825`；珊瑚不变。
- 字体：系统无衬线栈（参考的商用字体不可得，已收紧字距替代，见审计 §4）。
- 每张体积 3–7 KB（16 个文件共 77 KB）。

## 2. 撤下清单

| 撤下对象 | 数量 | 原因 |
| --- | --- | --- |
| Paper Signal 场景图（480×336） | 62 | 编号徽章、青绿主色、星芒、人物插画均为自造语言，与参考无关（审计 §2 第 1–4 条） |
| Paper Signal 横幅（1200×400） | 48 | 同上，且 1200×400 不是参考的画布比例 |
| 状态 spot（96×96） | 12 | 参考的状态表达是"发光标记 + 色点胶囊 + 行为短句"，不是图标 + 说明 |
| 多语变体（zh / zh-Hant / ar） | 全部 | 本轮只做英文；多语资产冻结，不再生成 |
| frontpost 侧接入提交 3 个 | 3 | 已 revert：`a4b1764`、`684cce0`、`eca2288` |

## 3. 未上线（有意不做）

- `/help/mcp` 的 `#capabilities`、`#other-clients`、`#scopes`：该页不渲染这几节，图无处安放。
- `/terms`、`/cookie-policy`：无插画位。
- `/help/referral`：页面自带 hero，再叠横幅属重复表达。
- 其余 20 个语种：沿用英文图 + 页面既有 alt 回落。
