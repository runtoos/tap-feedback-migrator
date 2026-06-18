# Material Components

类别：ListTile 属于大面积入口；ElevatedButton 属于有背景按钮；TextButton 属于无背景元素。参数见 `spec/effect-spec.md`。

## ListTile

```dart
class AppListTile extends StatelessWidget {
  const AppListTile({
    super.key,
    required this.title,
    this.onTap,
  });

  final Widget title;
  final VoidCallback? onTap;

  @override
  Widget build(BuildContext context) {
    return TapFeedback(
      onTap: onTap,
      scaleFactor: 0.99,
      opacity: 1.0,
      overlayMode: TapFeedbackOverlayMode.auto,
      overlayStrength: 0.12,
      backgroundColor: Colors.white,
      child: IgnorePointer(
        child: ListTile(
          title: title,
          onTap: onTap == null ? null : () {},
        ),
      ),
    );
  }
}
```

## ElevatedButton

```dart
class AppButton extends StatelessWidget {
  const AppButton({
    super.key,
    required this.label,
    this.onPressed,
  });

  final String label;
  final VoidCallback? onPressed;

  @override
  Widget build(BuildContext context) {
    final buttonShape = RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(8),
    );

    if (onPressed == null) {
      return ElevatedButton(
        onPressed: null,
        style: ElevatedButton.styleFrom(shape: buttonShape),
        child: Text(label),
      );
    }

    return TapFeedback(
      onTap: onPressed,
      scaleFactor: 0.96,
      opacity: 1.0,
      overlayMode: TapFeedbackOverlayMode.auto,
      overlayStrength: 0.14,
      backgroundColor: Theme.of(context).colorScheme.primary,
      shapeBorder: buttonShape,
      child: IgnorePointer(
        child: ElevatedButton(
          onPressed: () {},
          style: ElevatedButton.styleFrom(shape: buttonShape),
          child: Text(label),
        ),
      ),
    );
  }
}
```

## TextButton

```dart
TapFeedback(
  onTap: openTerms,
  scaleFactor: 1.0,
  opacity: 0.50,
  overlayMode: TapFeedbackOverlayMode.none,
  child: IgnorePointer(
    child: TextButton(
      onPressed: () {},
      child: const Text('Terms'),
    ),
  ),
)
```
