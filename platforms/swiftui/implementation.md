# SwiftUI Implementation

先读 `spec/effect-spec.md`。

## 扫描

```bash
rg "Button\\(|onTapGesture|onLongPressGesture|TextField\\(|NavigationLink\\(|gesture\\(" .
rg "DragGesture|MagnificationGesture|RotationGesture|simultaneousGesture|highPriorityGesture" .
```

## 实现优先级

1. 项目已有 `ButtonStyle`：扩展统一 style。
2. 新增 `TapFeedbackButtonStyle`。
3. 复杂 gesture 按 spec 跳过。

## ButtonStyle 模板

```swift
struct TapFeedbackButtonStyle: ButtonStyle {
    let scale: CGFloat
    let opacity: Double

    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? scale : 1)
            .opacity(configuration.isPressed ? opacity : 1)
            .animation(.spring(response: 0.22, dampingFraction: 0.78), value: configuration.isPressed)
    }
}
```

## 分类映射

- 有背景按钮：`scale=0.96`，overlay 用 `.overlay` + 同 shape mask。
- 大面积入口：`scale=0.99`，overlay `0.12`。
- 输入类：不缩放；保留 `FocusState`。
- 无背景元素：`scale=1.0`，`opacity=0.50`。

## 平台坑

- overlay 必须和 `.clipShape(...)` 使用同一个 shape。
- `Button` 优先于 `onTapGesture`，保留可访问性。
- `TextField` 不要用会抢焦点的外层手势；用 `FocusState`。
- `NavigationLink` 如已有系统反馈，产品未要求时不要重复包。

## 校验

```bash
xcodebuild test
swift test
```
