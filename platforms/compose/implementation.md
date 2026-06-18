# Jetpack Compose Implementation

先读 `spec/effect-spec.md`。

## 扫描

```bash
rg "Modifier\\.clickable|Button\\(|IconButton\\(|Card\\(|TextField\\(|OutlinedTextField\\(|combinedClickable" app src
rg "pointerInput|detectDragGestures|detectTransformGestures|swipeable|draggable|scrollable" app src
```

## 实现优先级

1. 项目已有 Design System Button/Card：改封装层。
2. 新增 `tapFeedback` Modifier。
3. 复杂 `pointerInput` 按 spec 跳过。

## Modifier 模板

```kotlin
fun Modifier.tapFeedback(
    pressedScale: Float,
    pressedAlpha: Float = 1f,
): Modifier = composed {
    val interaction = remember { MutableInteractionSource() }
    val pressed by interaction.collectIsPressedAsState()
    val scale by animateFloatAsState(if (pressed) pressedScale else 1f)
    val alpha by animateFloatAsState(if (pressed) pressedAlpha else 1f)

    graphicsLayer {
        scaleX = scale
        scaleY = scale
        this.alpha = alpha
    }.clickable(interactionSource = interaction, indication = null) {}
}
```

## 分类映射

- 有背景按钮：`pressedScale=0.96`，overlay `0.14`。
- 大面积入口：`pressedScale=0.99`，overlay `0.12`。
- 输入类：不缩放；保留 `FocusRequester`。
- 无背景元素：`pressedScale=1.0`，`alpha=0.50`。

## 平台坑

- `clickable` 不要重复嵌套；统一一个 `interactionSource`。
- overlay 用 `drawWithContent`，shape 必须复用同一个 `Shape`。
- Material `Button` 默认 indication 如要替换，设 `indication = null`。
- `TextField` 不要破坏 focus 和 keyboard。

## 校验

```bash
./gradlew ktlintCheck
./gradlew test
./gradlew assembleDebug
```
