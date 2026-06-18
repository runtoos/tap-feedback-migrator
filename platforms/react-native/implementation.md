# React Native Implementation

先读 `spec/effect-spec.md`。

## 扫描

```bash
rg "onPress=|TouchableOpacity|TouchableHighlight|Pressable|TouchableWithoutFeedback|onLongPress=|TextInput" src app
rg "PanResponder|GestureDetector|react-native-gesture-handler|Swipeable|Draggable|onPan|onGesture" src app
```

## 实现优先级

1. 项目已有 `Pressable` / `AppButton`：改封装层。
2. 新增 `TapFeedback`，基于 `Pressable`。
3. 复杂手势交给 spec 安全拦截。

## 模板

```tsx
function TapFeedback({
  children,
  onPress,
  style,
  scaleFactor = 0.96,
  opacity = 1,
  overlayColor,
}) {
  const pressedStyle = ({ pressed }) => [
    style,
    pressed && {
      transform: [{ scale: scaleFactor }],
      opacity,
    },
  ];

  return (
    <Pressable onPress={onPress} style={pressedStyle}>
      {children}
      {/* overlay 用绝对定位 View；borderRadius 必须和容器一致 */}
    </Pressable>
  );
}
```

## 分类映射

- 有背景按钮：`scaleFactor=0.96`，overlay `0.14`。
- 大面积入口：`scaleFactor=0.99`，overlay `0.12`。
- 输入类：`scaleFactor=1.0`，保留 `TextInput.focus()`。
- 无背景元素：`scaleFactor=1.0`，`opacity=0.50`。

## 平台坑

- `TouchableOpacity` 自带 opacity；迁移时避免和 spec opacity 叠加。
- overlay 需要 `StyleSheet.absoluteFillObject`，父容器要有 `overflow: "hidden"` 和一致 `borderRadius`。
- `TextInput` 不要包到影响键盘焦点；需要时用外层 `Pressable` 调 `ref.current?.focus()`。
- `react-native-gesture-handler` 复杂手势默认跳过。

## 校验

```bash
npm run lint
npm test
npm run typecheck
```
