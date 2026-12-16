# 插画资产盘点与分批计划

> 适用范围：frontpost（前端 Web / 移动端文档与帮助中心）与 frontpost-design（设计系统文档站、品牌页）。
> 盘点口径：2026-12-16 的仓库状态；页面以路由为单位，图片以磁盘资产为单位。
> 配套规范：[illustration-system.md](illustration-system.md)；机器可读清单：[../illustrations/manifest.json](../illustrations/manifest.json)。

## 1. 结论摘要

1. **帮助文档是插画缺口最集中的地方。** `/help/*` 共 16 个路由，只有 4 个有横幅插画（getting-started、guide、faq、feedback），其余 12 个整页无图；页面内唯一的"截图"是 Zotero 授权页，而且只有中文版和英文版引用。
2. **现有插画与设计系统不在同一套语言里。** 8 张横幅是插画师手绘的动漫风宇航员（1800×600 WebP），配色为粉、薄荷、赭黄等高饱和色，不在 Token 内；它们与纸白／墨色的界面并置时，像"另一款产品"。
3. **同一页面在不同语种里资产不一致。** 新闻页 `/press` 的品牌素材：中文 4 张、英文 3 张、阿拉伯语 2 张；Zotero 截图只出现在中英文，阿拉伯语页面没有。
4. **图片里的文字不可本地化。** Zotero 截图是英文界面 + 手绘绿框，出现在中文与阿拉伯语页面；26 种语言共用同一张图，等于 22 个语种永远看到英文截图。
5. **暗色模式没有插画方案。** 截图是白底，暗色页面出现刺眼白块；用例页的示意图用固定十六进制颜色（`#53c9ef`、`#9c9fe8` 等）铺在亮色底板上，暗色下不变。
6. **系统里已经有一套可复用的正确做法**：`use-case-article-illustrations.tsx` 用 CSS 变量、1.1–1.5px 细线、640×280 画布、三语 figcaption。新体系应继承它，而不是另起一套。
7. **语言无关是这套体系的硬约束。** 43 个文档页中，人工撰写只有 zh-CN / zh-TW / en / ar 四种，其余 22 个语种回落英文内容；插画一旦含文字，就必然出现"英文图 + 阿拉伯语界面"的错配。

## 2. 语种与方向基线

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 可访问语种 | 26 | `frontend/shared/locale.ts` 的 `appLocales` |
| 人工撰写语种 | 4 | zh-CN / zh-TW / en / ar（`document-pages.ts` 中的 `zh` / `zhTw` / `en` / `ar`） |
| 回落 | 22 语种 → 英文 | `withLocaleFallback` |
| RTL 语种 | 2 | `ar`、`he` |
| 法律页语种 | 3 | `/terms`、`/privacy`、`/cookie-policy`、`/copyright` 仅 zh-CN / zh-TW / en |
| 简报正文语种 | 24 | `deliveryLocales`，与界面语言分开设置 |

**对插画的直接要求：** 画布内零文字、零数字、零方向性品牌标记；文案全部由 HTML 的 `alt` / `figcaption` 承担，并随语种切换。这样 26 个语种、2 个方向共用一套资产，维护成本与语种数解耦。

## 3. frontpost 文档页清单

图例：**现图** = 该页当前插画；**暗色** = 是否有暗色适配；**RTL** = 是否会随方向镜像；状态码见 §3.4。

### 3.1 帮助文档（16 个路由，Batch 1–2 主战场）

| 页面 | 路由 | 语种 | 段落 | 现图 | 尺寸/格式 | 暗色 | RTL | 状态 | 目标资产（Batch） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 开始使用 | `/help/getting-started` | 26/人工 4 | 8 | `frontpost-quickstart.webp` | 1800×600 WebP 87KB | 否（固定深底） | 否（含文字化构图） | `旧图-风格冲突` | `fp-ill-banner-help-getting-started`（B1，替换旧图） |
| 使用指南 | `/help/guide` | 26/人工 4 | 7 | `frontpost-guide.webp` | 1800×600 WebP 77KB | 否 | 否 | `旧图-风格冲突` | `fp-ill-banner-help-guide`（B2） |
| 邮件投递 | `/help/email-delivery` | 26/人工 4 | 6 | — | — | — | — | `缺图` | `fp-ill-banner-help-email-delivery`（B1） |
| 支持的语言 | `/help/languages` | 26/人工 4 | 5 | — | — | — | — | `缺图`（最依赖 RTL 的页面） | `fp-ill-banner-help-languages`（B1） |
| RSS | `/help/rss` | 26/人工 4 | 5 | — | — | — | — | `缺图` | `fp-ill-banner-help-rss`（B1） |
| MCP | `/help/mcp` | 26/人工 4 | 8 | — | — | — | — | `缺图` | `fp-ill-banner-help-mcp`（B1） |
| 阅读档位 | `/help/reading-levels` | 26/人工 4 | 6 | — | — | — | — | `缺图` | `fp-ill-banner-help-reading-levels`（B1） |
| 人机验证 | `/help/verification` | 26/人工 4 | 7 | — | — | — | — | `缺图` | `fp-ill-banner-help-verification`（B1） |
| 区域公益价 | `/help/regional-pricing` | 26/人工 4 | 5 | — | — | — | — | `缺图` | `fp-ill-banner-help-regional-pricing`（B1，与币种共用） |
| 退款 | `/help/refunds` | 26/人工 4 | 5 | — | — | — | — | `缺图` | `fp-ill-banner-help-refunds`（B2） |
| 常见问题 | `/help/faq` | 26/人工 4 | 6 | `frontpost-faq.webp` | 1800×600 WebP 80KB | 否 | 否 | `旧图-风格冲突` | `fp-ill-banner-help-faq`（B2） |
| AI 点数 | `/help/ai-billing` | 26/人工 4 | 7 | — | — | — | — | `缺图` | `fp-ill-banner-help-ai-billing`（B1） |
| 支付币种 | `/help/currencies` | 26/人工 4 | 3 | — | — | — | — | `缺图` | 复用 regional-pricing/cu…（B2） |
| 反馈与建议 | `/help/feedback` | 26/人工 4 | 4 | `frontpost-feedback.webp` | 1800×600 WebP 71KB | 否 | 否 | `旧图-风格冲突` | `fp-ill-banner-help-feedback`（B2） |
| 邀请奖励 | `/help/referral` | 26/人工 4 | 8 | — | — | — | — | `缺图` | `fp-ill-banner-help-referral`（B1） |
| 教育优惠 | `/help/student-pricing` | 26/人工 4 | 6 | — | — | — | — | `缺图` | `fp-ill-banner-help-student-pricing`（B1） |
| 帮助中心索引 | `/help` | 26/人工 4 | — | — | — | — | — | `缺图` | `fp-ill-banner-help-centre`（B2） |
| Zotero 段内图 | `/help/getting-started#zotero` | 中·英 | 1 | `help/zotero-new-key.png` | 1622×1082 PNG 139KB | 否（白底） | 否 | `截图-含英文` | `fp-ill-scene-help-zotero-authorize`（B1，替换截图） |

### 3.2 产品与公司文档（5）

| 页面 | 路由 | 语种 | 现图 | 尺寸 | 暗色 | 状态 | 目标 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 关于我们 | `/about` | 26/人工 4 | `frontpost-about.webp` | 1800×600 70KB | 否 | `旧图-风格冲突` | B3 重绘为系统 banner |
| 方法论 | `/method` | 26/人工 4 | `frontpost-method.webp` | 1800×600 89KB | 否 | `旧图-风格冲突` | B3 |
| 加入我们 | `/careers` | 26/人工 4 | `frontpost-careers.webp` | 1800×600 72KB | 否 | `旧图-风格冲突` | B4（涵盖雇主品牌，可保留手绘为特例） |
| 媒体与合作 | `/press` | 26/人工 4 | `frontpost-press.webp` + 品牌素材画廊 | 1800×600 66KB；画廊 4/3/2 张 | 部分（`appearance` 标记） | `旧图-风格冲突` + `语种不一致` | B3：横幅重绘；画廊按语种补齐并改用品牌页链接 |
| 无障碍 | `/accessibility` | 26/人工 4 | — | — | — | `缺图` | B3 |

### 3.3 使用案例（19）与法律（4）

| 分组 | 页面数 | 现图 | 问题 | 目标 |
| --- | --- | --- | --- | --- |
| 使用案例总览 | 1（`/use-cases`） | 12 种 `SolutionScene` / 6 种 `PersonaIllustration`，360×252 | 亮色霓虹底板（`#53c9ef`、`#f24d6a`、`#9c9fe8`…），不在 Token 内；暗色下不变 | B3 迁移到 `scene` 档 token 配色 |
| 使用案例详情 | 18（`/use-cases/*`） | 12 张 `FigureScene` 640×280 + 6 张 persona | 每页 `--case-accent` 是硬编码十六进制；暗色统一回落到 `brand-text`，亮暗不一致 | B3 迁移到 `scene` 档 + 统一 accent 规则 |
| 法律 | 4 | — | 无需插画（一致） | 保持无图，仅记录 |

### 3.4 状态码

- `旧图-风格冲突`：有图，但风格、配色或画幅与设计系统不一致，应替换。
- `截图-含英文`：界面截图，含不可本地化文字，且不随主题变化。
- `缺图`：页面正文无任何视觉锚点。
- `语种不一致`：同一页面在不同语种引用的资产数量或内容不同。

### 3.5 统计

| 指标 | 数量 |
| --- | --- |
| 文档路由 | 43（帮助 16 + 产品 5 + 案例 19 + 法律 4，其中 `/help` 索引单列） |
| 有横幅插画的文档页 | 8（全部为动漫风 WebP） |
| 无任何插画的文档页 | 30 |
| 页面内截图 | 1（Zotero，2 个语种引用） |
| 页面内示意图 | 12（使用案例详情）+ 18（总览卡片）|
| 需替换的旧资产 | 9 张 WebP + 1 张 PNG 截图 |
| 需新增的 banner 资产 | 12（Batch 1）+ 6（Batch 2/3） |
| 需新增的场景资产 | 1（Zotero）+ 12（案例迁移） |

## 4. frontpost-design 盘点

| 位置 | 数量 | 现状 | 判断 |
| --- | --- | --- | --- |
| `docs/*.md` | 10 篇 | 纯文本，仅 `motion-easing.md` 引用 1 张动效示意 | 规范文档不缺文字，缺"视觉示例"；插画规范需自带示例 |
| `docs.html` | 1 页 | 28 个 `doc-section`，覆盖哲学、Token、组件、图标、页面案例 | 没有插画章节；组件演示都是 HTML 模拟，无插画位 |
| `index.html` | 1 页 | 使命与三大能力卡片，无插画 | 可作为插画首个对外展示位 |
| `brand/frontpost-brand-design.html` | 1 页 | Lockup、星形 logo、明暗与 RTL 变体、下载 | 星形是插画体系的锚点，需在此页交叉引用插画规范 |
| `brand/` | 14 SVG + 16 PNG（`png/{light,dark,neumorphic}`） | 品牌资产完整 | 插画复用星形几何，不新增品牌资产 |
| `assets/` | 样式、交互脚本、Lottie（26MB） | 已有动效素材 | 插画不进入 Lottie 流程，避免体积膨胀 |
| `locales/{zh,en,ar}` | 各 ~869 键 | 三语齐全 | 插画展示页必须三语齐备，否则违反本仓库惯例 |

**缺口：** frontpost-design 没有任何插画体系内容——没有规范、没有资产目录、没有展示页。这是本次要补的核心。

## 5. 分批计划

批次按"页面价值 × 缺口严重度"排序，每批都以"规范先行、样例验收、再批量"推进。

### Batch 0 · 规范与地基（本次完成）
- `docs/illustration-system.md`：风格原则、网格、线条、配色、明暗、RTL、响应式、无障碍、资产规范、验收清单。
- `docs/illustration-inventory.md`：本文件。
- `illustrations/` 目录与命名约定、`manifest.json`。
- `illustrations.html`：可视化展示页（明暗切换、RTL 镜像、尺寸阶梯、正反例）。

### Batch 1 · 帮助文档核心 12 页（本次完成）
- 12 张 3:1 banner（明暗双版本）+ 1 张 Zotero 授权场景图。
- 覆盖：getting-started、email-delivery、languages、rss、mcp、reading-levels、verification、regional-pricing、ai-billing、referral、student-pricing、help-centre。

### Batch 2 · 帮助文档收尾
- 旧图替换：faq、feedback、guide、getting-started（改接新 banner）。
- 补齐：refunds、currencies（与 regional-pricing 共用）、accessibility。
- 帮助中心索引页接入 banner。

### Batch 3 · 使用案例与产品页
- 12 张 `FigureScene` 迁移到 `scene` 档 token 配色，替换硬编码 `--case-accent`。
- 6 张 persona 插图同批迁移。
- about / method / press 横幅重绘；press 品牌画廊按语种补齐。

### Batch 4 · 移动端与边缘页面
- 移动端帮助与关于页（`frontend/mobile`）接入同源资产。
- Web 空状态、错误页、订阅成功页等 spot 级图形。

## 6. 迁移与替换原则

1. **先立标准，再动页面。** 任何页面接入前，资产必须在本仓库通过 §16 验收清单。
2. **一页一图，不重复叙事。** banner 只承担"这一页在讲什么"，正文细节交给 HTML 与场景图。
3. **替换不留双份。** 旧 WebP 在新 banner 上线同一提交中删除，避免两套并存。
4. **语种一致性按资产数校验。** 同一页面在所有语种必须引用同一资产集合；差异只允许出现在 `alt` / `figcaption`。
5. **前端集成只做接线。** 页面代码的改动限制在：引入资产、传 `alt`、设置 `dir` 镜像类；不改版式。

## 7. 仍未覆盖 / 需要决策

| 项 | 说明 | 建议 |
| --- | --- | --- |
| 动漫风宇航员是否整体退役 | 它已用于 8 个页面，具备一定品牌识别 | 保留为 `/careers`、`/press` 等品牌向页面的"编辑插画"特例，产品/帮助文档一律改用 Paper Signal；在规范中写明适用边界 |
| 26 语种的 alt 文案 | 当前 banner 只有 zh/en/ar 三语 alt 数组 | `manifest.json` 提供三语基准，其余语种沿用英文 alt，待翻译流程补齐 |
| 移动端插画 | Expo 端帮助页目前无插画 | Batch 4，先复用 Web 同源 SVG（`aspect-ratio` 3:1） |
| 插画与动效 | 现有 Lottie 体积 26MB | 插画默认静态；如需微动效，用 CSS 而非 Lottie |
| 图片体积预算 | 旧 WebP 66–89KB/张 | 新 SVG 单张目标 ≤ 14KB（gzip 后 ≤ 5KB） |
