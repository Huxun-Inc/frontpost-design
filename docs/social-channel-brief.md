# 前沿邮报 · 对外渠道视觉要点（推广运营版）

> 适用范围：X、小红书、YouTube 的封面、配图、海报。
> 依据：`frontpost-design` 仓库现有规范与资产汇总，不新增规则。仓库没有定义的数值一律标注**「规范未定义」**，请勿自行补值。

## 1. 总体基调

- 关键词：Editorial、Fresh、Intelligent、Calm、有瘾性但不廉价（`docs/visual-language.md` 品牌关键词）。
- 方向是「高级信息流 + 轻编辑感」：专业感来自信息质量与来源，不靠深色、玻璃、公式堆砌（`docs/design-philosophy.md` 视觉气质 / 反目标）。
- 不做论文数据库皮肤、不做空洞学术感、不做只喊口号的营销页（`docs/design-philosophy.md` 反目标）。

## 2. 颜色：用什么、怎么用

核心 Token（`tokens/design-tokens.json` → `color`）：

| Token | 值 | 用途 |
| --- | --- | --- |
| `brand` | `#264653` 深海青 | 品牌主色、深色底、标识主色 |
| `accent` | `#A8DDDC` 浅青 | 强调填充、知识锚点 |
| `paper` | `#F7F7F5` 纸白 | 浅色底，接近纸张、不偏黄 |
| `surface` | `#FFFFFF` | 卡片/白底 |
| `ink` | `#1F3238` | 正文墨色 |
| `inkMuted` | `#6B716F` | 次级文本 |
| `proof` / `moss` / `ochre` / `violet` | `#B75D46` / `#6F7B52` / `#C99B3B` / `#736283` | 少量状态色与点缀 |
| `warmNote` | `#FFF9E8` | 浅色提示底 |

使用规则：

- 色彩骨架＝**纸白底 + 墨黑字 + 青蓝知识锚点 + 少量状态色**，避免「学术蓝铺满屏幕」（`docs/visual-language.md` 色彩）。
- 青蓝只用于关键动作、推荐锚点、收藏状态、编号；不把整个画面染成蓝色（`docs/visual-language.md`；`docs/design-philosophy.md` 视觉气质）。
- 成功绿只用于同步、完成、正向；警示橙只用于提醒和异常，**不用于品牌表达**（`docs/visual-language.md`）。
- 浅青、`brandSoft` 这类浅色按「填充/底」使用；任何文字对比度须达 WCAG AA（`docs/internationalization-accessibility.md` 可访问性）。
- **配色比例：规范未定义。** 仓库只有「少量状态色」「不铺满屏幕」的定性要求，没有 60-30-10 或百分比数值。可执行口径：纸白或深海青作大面积底，青蓝仅作小面积点缀；具体比例需设计确认。

## 3. 字体与字号

- 品牌字标字体：英文 **Newsreader**，中文 **Noto Serif SC / 思源宋体**。仅用于 Logo、Hero 标题、品牌海报标题，**不用于正文**（`brand/frontpost-brand-design.html` 品牌字体章节；文案见 `locales/zh/common.json` `brand.type*`）。
- 界面与正文：Noto Sans SC / Inter / 系统 sans；数字使用 UI 字体（`tokens/design-tokens.json` → `font`；`docs/visual-language.md` 字体）。
- 禁止：Times New Roman / 新罗马 / 传统宋体式大标题；按钮与导航不用 serif；正文不使用负字距（`docs/visual-language.md`；`docs/design-philosophy.md` 字体态度）。
- 字号层级（界面 Token，`tokens/design-tokens.json` → `typeScale`）：

| 层级 | 字号 / 行高 / 字重 |
| --- | --- |
| display | 48 / 1.15 / 800 |
| headline | 28 / 1.3 / 700 |
| title1 | 22 / 1.35 / 700 |
| title2 | 18 / 1.4 / 600 |
| body | 15 / 1.6 / 400 |
| bodySmall | 14 / 1.55 / 400 |
| caption | 12 / 1.5 / 500 |
| micro | 11 / 1.4 / 500 |

- 上述是界面 px 层级；**封面画布上的字号换算与最小可读字号，规范未定义。**
- 论文标题不强行翻译；来源、作者、DOI、arXiv ID 保持原文（`docs/internationalization-accessibility.md` 混排）。

## 4. Logo 使用

可用变体（`brand/` 目录 + `brand/frontpost-brand-design.html` 图形标识/下载资产章节）：

- 完整标识：英文浅色 / 英文深色 / 中文浅色 / 中文深色，共 4 个 lockup（`frontpost-lockup-{en,zh}-{light,dark}.svg`）。
- 简化标识：浅色 / 深色，另有 RTL 版（`frontpost-simplified-{light,dark}[-rtl].svg`），用于 favicon、小尺寸展示。
- 单色四芒星：深海青版用于浅底、纸白版用于深底，均无底色（`frontpost-star-teal.svg` / `frontpost-star-white.svg`）。
- 有底方形 Logo：纸白底 + 深海青星、深海青底 + 纸白星，PNG 16–1024（`brand/png/{light,dark}/`）。
- 拟态版 PNG：仅用于 App 图标、启动页等少数高质感场景，不用于常规配图（`frontpost-brand-design.html` 拟态版资产）。

明暗与单色：

- 浅色＝纸白底 + 深海青四芒星；深色＝深海青底 + 纸白四芒星（`frontpost-brand-design.html` 应用规则 Light / Dark）。
- 单色变体目前只有「深海青 / 纸白」两种；**纯黑、灰度单色版：规范未定义。**

净空与尺寸：

- 画布为 8×8 网格，星宽约 6/8 画布，App 图标圆角为 2/8（`brand.rulesCanvas/Width/Radius`）。
- 净空：网格规范写「1x minimum」，图形规范同时要求「符号四周等宽净空不小于符号宽度的 50%」（`brand.rulesSafe` / `brand.graphicBrandValue2`）。**两处数值不一致**，对外物料按更大的 50% 执行，并向设计确认。
- 四芒星最小尺寸不小于 24px，保证细节可辨；小尺寸导出档位 16 / 32 / 48 / 64 / 128 px（含 16px 档，但以 24px 最小尺寸为准）。
- **完整 lockup 的最小尺寸：规范未定义。**
- 社交头像：文案把简化标识列为头像用途，但该 SVG 实际是 900×300 横版字标；**方形头像用哪种资产，规范未定义**，建议先用有底方形 PNG 并找设计确认。

禁止：

- 不加发光；不混排中英文（中、英标识分开使用，不自行拼成一个 lockup）；不扩展成多芒星；成品不带网格、轴线、角度等辅助线（`brand.rulesAvoid`）。
- 不做紫蓝 AI 渐变、不加镜头光、不让背景装饰抢走标识主角、不做「满天银河」（`brand.graphicAvoid`；`brand.graphicToneValue`）。
- 新星「升起」的构图只用于 Hero、启动页、品牌海报，不与 Logo 合并（`brand.graphicOrbitValue` / `brand.graphicBrandValue3`）。
- 四芒星不作为常规 UI 图标使用。
- `frontpost-reference-logo.svg`、`frontpost-logo-dark.svg` 是工程参考稿，文件内注明 not final trademark master artwork，**不要直接当成品交付**。

## 5. 留白、圆角与安全边距

- 间距 Token：4 / 8 / 12 / 16 / 20 / 24 / 32 / 48 / 64（`tokens/design-tokens.json` → `space`）。
- 圆角 Token：6 / 8 / 12 / 16 / 20 / 24 / pill 999，统一连续曲率 `superellipse(1.45)`（`tokens/design-tokens.json` → `radius` / `cornerShape`）。
- 气质要求：圆角克制、阴影轻、留白足，主要用于边框与留白建立层级（`docs/design-philosophy.md`；`docs/visual-language.md` 圆角规范）。
- **渠道安全边距未定义**：X / 小红书 / YouTube 的画幅尺寸、平台 UI 遮挡安全区、四周留白数值，仓库均未规定；仓库只定义了 Logo 自身净空。

## 6. 暗色模式

- 不用纯黑背景，用接近墨黑的深灰；层级靠边框、轻阴影、明度差，不依赖高饱和蓝；蓝色在暗色下提高明度；正文对比优先（`docs/internationalization-accessibility.md` 暗黑模式）。
- 暗色物料使用 `*-dark` 资产（Logo、星标），不要把浅色标识压在深底上。
- 暗色数值目前只在站点样式中定义：`paper #111318`、`surface #1A1D24`、`ink #E8E8E8`、`brand #A8DDDC`（`assets/styles.css` → `[data-theme="dark"]`）；**`tokens/design-tokens.json` 尚未收录暗色 Token**，引用时请注明来源，跨端落地仍以 Token 为准。

## 7. 多语言与 RTL

- 阿拉伯语必须 `lang="ar" dir="rtl"`；导航从右到左，卡片内容右起，收藏按钮移到左侧；方向性图标（返回、下一篇）镜像，星标 / 刷新 / 耳机等非方向性图标不镜像；数字、英文论文名、arXiv 分类保持可读（`docs/internationalization-accessibility.md`）。
- 品牌资产：RTL 使用 `frontpost-simplified-*-rtl.svg`；RTL 版式下标识位置相应镜像（`brand/frontpost-brand-design.html` RTL 样式与资产切换）。
- 文案扩展：按钮预留 30%–50% 宽度，长文本容器不写死像素高度，卡片标题 2–3 行（`docs/internationalization-accessibility.md`；`docs/component-system.md`）。
- 无障碍：文字对比度达 WCAG AA；图形按钮需可访问名称；动效尊重 `prefers-reduced-motion`（`docs/internationalization-accessibility.md` 可访问性）。
- 视频字幕、图片替代文本、口播稿规范：**规范未定义。**

## 8. 未定义项（需设计补充后再执行）

1. 各渠道画幅尺寸、分辨率、导出格式与文件体积。
2. 平台安全区（头像、账号信息、UI 遮挡）与四周留白数值。
3. 配色面积比例、封面字号与画布的比例、最小可读字号。
4. 完整 lockup 的最小尺寸；社交头像应使用的方形资产。
5. 纯黑 / 灰度单色 Logo 变体。
6. 视频封面动效、字幕样式与图文模板。
