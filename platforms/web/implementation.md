# Web Implementation

先读 `spec/effect-spec.md`。适用于 HTML、React Web、Vue、Svelte。

## 扫描

```bash
rg "onClick=|onclick=|@click=|v-on:click=|addEventListener\\(['\"]click|<button|role=['\"]button|tabIndex|cursor:\\s*pointer" src app pages components
rg ":active|:hover|framer-motion|whileTap|onPointerDown|onMouseDown|onTouchStart" src app pages components
```

## 实现优先级

1. 已有 `Pressable` / `Button` / motion 封装：改封装层。
2. 普通 DOM：新增 `TapFeedback` 组件或 CSS class。
3. 纯 CSS 足够：用 `:active`，不要加 JS 状态。

## React 模板

```tsx
function TapFeedback({ className, children, ...props }) {
  return (
    <button className={`tap-feedback ${className ?? ""}`} {...props}>
      {children}
    </button>
  );
}
```

```css
.tap-feedback {
  position: relative;
  transition: transform 140ms ease, opacity 140ms ease;
}
.tap-feedback::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  opacity: 0;
  background: var(--tap-overlay, rgba(0, 0, 0, 0.14));
  transition: opacity 140ms ease;
}
.tap-feedback:active {
  transform: scale(var(--tap-scale, 0.96));
  opacity: var(--tap-opacity, 1);
}
.tap-feedback:active::after {
  opacity: 1;
}
```

## 分类映射

- 有背景按钮：`--tap-scale: 0.96; --tap-overlay: rgba(0,0,0,.14)` 或暗底 `rgba(255,255,255,.30)`。
- 大面积入口：`--tap-scale: 0.99; --tap-overlay: rgba(0,0,0,.12)` 或暗底 `rgba(255,255,255,.30)`。
- 输入类：不缩放；用 focus ring 或 overlay，不能破坏输入焦点。
- 无背景元素：不用 overlay，`opacity: .50`。

## 平台坑

- 保留 keyboard accessibility：真实 `button` 优先；非 button 必须有 `role="button"` 和键盘处理。
- `border-radius: inherit` 只在父元素形状正确时可靠；复杂 clip 用 `overflow: hidden`。
- 已有 `:active` / motion 反馈且符合 spec 时不要重复包。

## 校验

```bash
npm run lint
npm test
npm run build
```
