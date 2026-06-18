# Complex Gesture Skip

结论：跳过。命中 `spec/effect-spec.md` 的复杂手势安全拦截。

```dart
GestureDetector(
  onTap: selectItem,
  onHorizontalDragUpdate: handleSwipe,
  onLongPress: startReorder,
  child: ReorderableTile(item: item),
)
```

报告示例：

```text
跳过：lib/.../xxx.dart
原因：同一区域同时包含 onTap、onHorizontalDragUpdate、onLongPress，属于复杂手势，不能自动包 TapFeedback。
```
