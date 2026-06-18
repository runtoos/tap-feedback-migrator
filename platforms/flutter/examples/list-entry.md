# List Entry

类别：大面积入口。参数见 `spec/effect-spec.md`。

## Page-Level Before

```dart
GestureDetector(
  onTap: () => Navigator.pushNamed(context, '/profile'),
  child: Row(
    children: [
      Avatar(user: user),
      Expanded(child: Text(user.name)),
      const Icon(Icons.chevron_right),
    ],
  ),
)
```

## Page-Level After

```dart
TapFeedback(
  onTap: () => Navigator.pushNamed(context, '/profile'),
  scaleFactor: 0.99,
  opacity: 1.0,
  overlayMode: TapFeedbackOverlayMode.auto,
  overlayStrength: 0.12,
  backgroundColor: Colors.white,
  child: Row(
    children: [
      Avatar(user: user),
      Expanded(child: Text(user.name)),
      const Icon(Icons.chevron_right),
    ],
  ),
)
```

## Reusable Component After

```dart
TapFeedback(
  onTap: onTap,
  scaleFactor: 0.99,
  opacity: 1.0,
  overlayMode: TapFeedbackOverlayMode.auto,
  overlayStrength: 0.12,
  backgroundColor: Colors.white,
  child: Text(title),
)
```
