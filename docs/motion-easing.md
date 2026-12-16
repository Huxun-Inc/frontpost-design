# 缓动规范

动效的任务是解释状态变化，而不是吸引注意力。FrontPost 的工作区展开、收起、浮层出现和文字进入都遵循“短、轻、可取消”的原则：内容仍然可读，动效不承担唯一的信息表达。

## 1. 基础参数

### 快速离开，末端减速

```css
--motion-duration-quick: 120ms;      /* 极短反馈：图标、hover */
--motion-duration-feedback: 160ms;   /* 按钮与控件反馈（产品默认） */
--motion-duration-page: 240ms;       /* 页面与内容进入 */
--motion-duration-panel: 280ms;      /* 侧栏、sheet、浮层 */
--motion-duration-image: 420ms;      /* 图片揭示 */

--ease-out: cubic-bezier(.22, 1, .36, 1);      /* 主缓动，产品 --motion-ease */
--ease-enter: cubic-bezier(.16, 1, .3, 1);     /* 内容入场 */
--ease-in-out: cubic-bezier(.65, 0, .35, 1);   /* 状态往返 */
--ease-image: cubic-bezier(.42, 0, 1, .42);    /* 图片揭示 */
--ease-skeleton: cubic-bezier(.42, 0, .58, 1); /* 骨架 shimmer */
```

这些值与 `tokens/design-tokens.json` 的 `motion` 节点同源，CSS 变量由 `tokens/tokens.css` 提供；产品侧实现见 `frontpost/frontend/web/src/style.css:333-336`。

曲线的四个参数分别是两个控制点的 `x/y` 坐标；`x` 必须在 `0..1` 之间。需要查曲线含义时，参阅 [MDN cubic-bezier](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/easing-function/cubic-bezier) 和 [MDN easing functions](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Easing_functions)。

### 状态使用方式

| 场景 | 时长 | 曲线 | 动画属性 |
| --- | ---: | --- | --- |
| 图标/按钮 hover | 120–160ms | `--ease-out` | `opacity`, `color`, `background-color`, `transform` |
| 按钮按下/加载 | 160ms | `--ease-out` | `opacity`, `filter`, `transform` |
| 侧栏展开/收起 | 280ms | `--ease-out` | `grid-template-columns`, `padding`, `opacity` |
| 侧栏文字错峰进入 | 150ms，延迟 65–95ms | `--ease-enter` | `opacity`, `transform` |
| 底部悬浮输入层 | 240ms | `--ease-out` | `opacity`, `transform`, `backdrop-filter` |
| 图片揭示 | 420ms | `--ease-image` | `opacity`, `filter: blur()`, `scale(1.035→1)` |
| 骨架 shimmer | 3.4s 循环 | `--ease-skeleton` | `transform: translateX(-400%→100%)` |

收起时不等待文字动画结束：文字先降低透明度并向边缘退出，容器同步收窄。展开和收起使用同一方向的空间关系，避免关闭时出现与打开不一致的“甩出”方向。

## 2. 实现约束

- 优先动画 `transform` 与 `opacity`；只有侧栏本身需要动画尺寸时才改变 `grid-template-columns`。
- 侧栏文字保留在 DOM 中，通过 `opacity`、`transform`、`visibility` 处理，避免 `display: none` 造成跳变。
- 文字错峰只用于建立层级，不超过 100ms；不能让用户等待内容出现。
- 动效不能遮住正文。悬浮输入层使用透明渐变和 `backdrop-filter`，让下方对话仍然可辨认而不是出现白色空洞；`prefers-reduced-transparency: reduce` 时改为不透明底色并关闭模糊（产品实现见 `style.css:8255-8258`）。
- 交互可以在动画中途再次触发，不能用不可取消的长动画阻塞操作。
- 图片揭示必须与真实加载事件绑定，禁止用定时器伪造；失败态直接显示占位，不再播放揭示。

## 3. 降级契约

```css
@media (prefers-reduced-motion: reduce) {
  /* 只关闭位移、闪烁、视差与自动滚动，保留透明度变化与最终状态 */
  *,
  *::before,
  *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}

@media (prefers-reduced-transparency: reduce) {
  .glass-surface {
    background: var(--paper);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```

要求：

- 每个新增动效都必须同时给出 reduced-motion 分支；产品当前有 44 处该查询，新增组件不得遗漏。
- 骨架屏在 reduced-motion 下只保留静态占位块，不保留 shimmer。
- 降级后信息不得丢失：进度、加载中、成功态仍然需要可感知（文字或静态图标）。

## 4. SVG 动态演示

下面的演示用同一条曲线展示“快速移动、末端减速”。实线是运动轨迹，圆点是正在移动的对象；`prefers-reduced-motion` 用户会看到静态终态。

![FrontPost 缓动曲线动态图](../assets/easing-demo.svg)

```html
<svg viewBox="0 0 640 220" role="img" aria-label="快速离开、末端减速的缓动曲线">
  <path d="M40 174 C 180 174 410 38 600 38" />
  <circle r="10" cx="40" cy="174">
    <animateMotion dur="1.2s" repeatCount="indefinite" path="M0 0 C 140 0 370 -136 560 -136" />
  </circle>
</svg>
```

动画只用于解释曲线和辅助理解；产品界面中的实现应使用 CSS token，避免每个组件单独发明一套参数。
