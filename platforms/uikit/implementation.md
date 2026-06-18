# UIKit Implementation

先读 `spec/effect-spec.md`。

## 扫描

```bash
rg "UIButton|UIControl|addTarget\\(|UITapGestureRecognizer|UITextField|UICollectionViewCell|UITableViewCell" .
rg "UIPanGestureRecognizer|UISwipeGestureRecognizer|UILongPressGestureRecognizer|UIPinchGestureRecognizer" .
```

## 实现优先级

1. `UIButton` / `UIControl` 子类：改公共子类或扩展。
2. Cell 点击：改 cell highlight/selected 反馈。
3. 手势识别器复杂组合：按 spec 跳过。

## UIControl 模板

```swift
final class TapFeedbackButton: UIButton {
    var pressedScale: CGFloat = 0.96
    var pressedOpacity: Float = 1

    override var isHighlighted: Bool {
        didSet {
            let scale = isHighlighted ? pressedScale : 1
            layer.opacity = isHighlighted ? pressedOpacity : 1
            UIView.animate(withDuration: 0.14) {
                self.transform = CGAffineTransform(scaleX: scale, y: scale)
            }
        }
    }
}
```

## 分类映射

- 有背景按钮：`pressedScale=0.96`，overlay `0.14`。
- 大面积入口：`pressedScale=0.99`，overlay `0.12`。
- 输入类：不缩放；保留 `becomeFirstResponder()`。
- 无背景元素：`pressedScale=1.0`，`opacity=0.50`。

## 平台坑

- overlay 用 `CALayer`，`cornerRadius` / `cornerCurve` / mask 必须和真实 view 一致。
- `UITableViewCell` / `UICollectionViewCell` 优先用 cell highlight。
- `UITextField` 外层 tap 不能影响 first responder。
- 系统 `UIButton.Configuration` 已有反馈时不要重复叠加。

## 校验

```bash
xcodebuild test
```
