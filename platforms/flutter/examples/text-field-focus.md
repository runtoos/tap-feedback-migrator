# Text Field Focus

类别：输入类。参数见 `spec/effect-spec.md`。必须保留聚焦行为。

```dart
class AppTextField extends StatefulWidget {
  const AppTextField({super.key});

  @override
  State<AppTextField> createState() => _AppTextFieldState();
}

class _AppTextFieldState extends State<AppTextField> {
  final _focusNode = FocusNode();

  @override
  void dispose() {
    _focusNode.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return TapFeedback(
      onTap: () => _focusNode.requestFocus(),
      scaleFactor: 1.0,
      opacity: 1.0,
      overlayMode: TapFeedbackOverlayMode.auto,
      overlayStrength: 0.12,
      backgroundColor: Colors.white,
      borderRadius: BorderRadius.circular(12),
      child: TextField(focusNode: _focusNode),
    );
  }
}
```
