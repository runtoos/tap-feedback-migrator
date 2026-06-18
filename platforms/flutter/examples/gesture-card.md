# Gesture Card

类别：大面积入口。参数见 `spec/effect-spec.md`。

## Before

```dart
GestureDetector(
  onTap: () => openDetail(product),
  child: ProductCard(product: product),
)
```

## After

```dart
TapFeedback(
  onTap: () => openDetail(product),
  scaleFactor: 0.99,
  opacity: 1.0,
  overlayMode: TapFeedbackOverlayMode.auto,
  overlayStrength: 0.12,
  backgroundColor: Colors.white,
  borderRadius: BorderRadius.circular(16),
  child: ProductCard(product: product),
)
```
