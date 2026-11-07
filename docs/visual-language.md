# 视觉语言

## 品牌关键词

- Editorial
- Fresh
- Intelligent
- Calm
- Addictive in a healthy way

## 色彩

主色采用纸白、墨黑、蓝色知识锚点和少量状态色，避免"学术蓝铺满屏幕"的观感。

- 背景：接近纸张的白，不偏黄。
- 正文：高对比墨黑。
- 次级文本：中性灰。
- 强调蓝：用于可点击、推荐锚点、收藏状态、编号。
- 成功绿：只用于同步、完成、正向状态。
- 警示橙：只用于提醒和异常，不用于品牌。

## 字体

字体方向要避开“论文期刊”和“学校数据库”的感受。不要使用 Times New Roman、新罗马、传统宋体式大标题，也不要为了显得专业而让界面变得疏离。

- 品牌标题：Noto Sans SC Black / Bold，或同类现代、饱满、干净的无衬线。
- 英文标题：使用现代 sans，不使用传统学术 serif。
- 中文标题：Noto Sans SC Bold / Black。
- 正文和 UI：SF Pro、Inter、Noto Sans SC。
- 数字：使用 UI 字体，保证 dashboard 清楚。

原则：

- 大标题可以有内容 App 的冲击力，但不要有期刊封面的距离感。
- 列表正文必须高可读。
- 按钮和导航不使用 serif。
- 不使用负字距。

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

推荐时长：

- 点击反馈：120-180ms。
- 页面进入：180-260ms。
- 底部 sheet：220-320ms。
- 刷新状态：不低于 400ms，避免闪烁。

下一章：[缓动规范](motion-easing.md)
