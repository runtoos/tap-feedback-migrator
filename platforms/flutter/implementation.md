# Flutter Implementation

Flutter 项目执行前必须先读 `spec/effect-spec.md`。本文件只说明 Flutter 专属扫描方式、组件模板、Material 特殊处理和校验命令，不重复定义效果参数。

## 扫描命令

```bash
rg "onTap:|onPressed:|onLongPress:|GestureDetector\\(|InkWell\\(|InkResponse\\(|ListTile\\(|IconButton\\(|TextButton\\(|ElevatedButton\\(|OutlinedButton\\(|FilledButton\\(|CupertinoButton\\(" lib test
rg "TextField\\(|TextFormField\\(|EditableText\\(|Dismissible\\(|Draggable\\(|ReorderableListView\\(|PageView\\(" lib
```

## Flutter 映射

- `GestureDetector`、`InkWell`、`InkResponse`、`ListTile(onTap)`、`onPressed` 组件是主要候选点。
- 没有统一组件时，按下方模板新增 `tap_feedback.dart` 和可选 `tap_feedback_theme.dart`。
- 如果项目已有公共组件导出文件，优先从公共导出文件引入；否则按项目现有风格直接 import。
- 不要随便引入新 package。

## 组件要求

- 按下瞬时到位：普通点击也能看到反馈，不需要长按。
- 松手用弹簧回弹：默认 `mass: 1.0, stiffness: 300, damping: 22`，体感接近 iOS 按钮。
- 不使用 `ColorFiltered`。overlay 用 `Container.foregroundDecoration` 画在子元素上方，尺寸自动跟随子元素；整个结果再放进 `Transform.scale`。
- `overlayMode` 只保留 `none` 和 `auto`。具体参数和叠色规则以 `spec/effect-spec.md` 为准。
- `shapeBorder` 一旦传值就完全忽略 `borderRadius` 和 `shape`，不做合并。
- 包裹 Material 按钮时，优先让外层 `shapeBorder` 和内部按钮 `style.shape` 复用同一个 `ShapeBorder` 对象。
- 不包含震动逻辑：震动属于业务行为，交给业务回调决定。

## Material 按钮处理

选择规则：

- Material 按钮统一用 `shapeBorder`，不要只靠 `borderRadius` 猜形状。
- 普通 `Container`、`Card`、自定义简单圆角区域才用 `borderRadius`。
- `shapeBorder` 一旦传值就完全忽略 `borderRadius` 和 `shape`。

Material 3 默认 shape：

| 按钮类型 | 默认 shape |
|---|---|
| `ElevatedButton` / `FilledButton` / `OutlinedButton` | `RoundedRectangleBorder(borderRadius: BorderRadius.circular(20))` |
| `TextButton` | `RoundedRectangleBorder(borderRadius: BorderRadius.circular(20))`；无背景时通常走 opacity |
| `IconButton` | 默认 `RoundedRectangleBorder(borderRadius: BorderRadius.circular(20))`，视觉上常被尺寸约束成接近圆形 |
| `FloatingActionButton` | 大 FAB 常用 `RoundedRectangleBorder(borderRadius: BorderRadius.circular(16))`，小 FAB 视主题可能是 `CircleBorder()` |

Checklist：

- 迁移前检查 `ThemeData` 里的 `elevatedButtonTheme`、`filledButtonTheme`、`outlinedButtonTheme`、`textButtonTheme`、`iconButtonTheme`、`floatingActionButtonTheme`。
- theme 有自定义 `ButtonStyle.shape` 或 `FloatingActionButtonThemeData.shape` 时，以 theme 实际值为准。
- theme shape 动态计算或无法静态确定时，列为人工检查。
- enabled 的 Material 按钮：外层 `TapFeedback(onTap: 原回调)`，内部按钮包 `IgnorePointer`，内部 `onPressed: () {}` 保持 enabled 视觉态。
- disabled 按钮：不要套 enabled 态 `TapFeedback + IgnorePointer`，直接返回原 disabled 按钮或同 shape 的 disabled 按钮。
- `shapeBorder` 和内部 `style.shape` 复用同一个 `ShapeBorder` 对象。

## 关闭 Material 水波纹

如果项目不使用 Material 水波纹风格，迁移前检查 `ThemeData`。没有关闭时，只补下面字段，不要重写整个主题：

```dart
ThemeData(
  splashFactory: NoSplash.splashFactory,
  highlightColor: Colors.transparent,
  splashColor: Colors.transparent,
)
```

## 建议文件

- `tap_feedback.dart`：点击反馈主组件
- `tap_feedback_theme.dart`：可选的全局配置组件

## tap_feedback_theme.dart

```dart
import 'package:flutter/material.dart';
import 'package:flutter/physics.dart';

enum TapFeedbackOverlayMode {
  none,
  auto,
}

class TapFeedbackTheme extends InheritedWidget {
  const TapFeedbackTheme({
    super.key,
    required this.data,
    required super.child,
  });

  final TapFeedbackThemeData data;

  static TapFeedbackThemeData? maybeOf(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<TapFeedbackTheme>()?.data;
  }

  static TapFeedbackThemeData of(BuildContext context) {
    return maybeOf(context) ?? const TapFeedbackThemeData();
  }

  @override
  bool updateShouldNotify(TapFeedbackTheme oldWidget) {
    return data != oldWidget.data;
  }
}

class TapFeedbackThemeData {
  const TapFeedbackThemeData({
    this.scaleFactor = 0.96,
    this.opacity = 1.0,
    this.overlayMode = TapFeedbackOverlayMode.none,
    this.overlayStrength = 0.12,
    this.backgroundColor,
    this.shapeBorder,
    this.shape,
    this.releaseSpring = const SpringDescription(
      mass: 1.0,
      stiffness: 300,
      damping: 22,
    ),
  });

  final double scaleFactor;
  final double opacity;
  final TapFeedbackOverlayMode overlayMode;
  final double overlayStrength;
  final Color? backgroundColor;
  final ShapeBorder? shapeBorder;
  final BoxShape? shape;
  final SpringDescription releaseSpring;

  TapFeedbackThemeData copyWith({
    double? scaleFactor,
    double? opacity,
    TapFeedbackOverlayMode? overlayMode,
    double? overlayStrength,
    Color? backgroundColor,
    ShapeBorder? shapeBorder,
    BoxShape? shape,
    SpringDescription? releaseSpring,
  }) {
    return TapFeedbackThemeData(
      scaleFactor: scaleFactor ?? this.scaleFactor,
      opacity: opacity ?? this.opacity,
      overlayMode: overlayMode ?? this.overlayMode,
      overlayStrength: overlayStrength ?? this.overlayStrength,
      backgroundColor: backgroundColor ?? this.backgroundColor,
      shapeBorder: shapeBorder ?? this.shapeBorder,
      shape: shape ?? this.shape,
      releaseSpring: releaseSpring ?? this.releaseSpring,
    );
  }

  @override
  bool operator ==(Object other) {
    return identical(this, other) ||
        other is TapFeedbackThemeData &&
            other.scaleFactor == scaleFactor &&
            other.opacity == opacity &&
            other.overlayMode == overlayMode &&
            other.overlayStrength == overlayStrength &&
            other.backgroundColor == backgroundColor &&
            other.shapeBorder == shapeBorder &&
            other.shape == shape &&
            other.releaseSpring == releaseSpring;
  }

  @override
  int get hashCode => Object.hash(
        scaleFactor,
        opacity,
        overlayMode,
        overlayStrength,
        backgroundColor,
        shapeBorder,
        shape,
        releaseSpring,
      );
}
```

## tap_feedback.dart

```dart
import 'package:flutter/material.dart';
import 'package:flutter/physics.dart';

import 'tap_feedback_theme.dart';

class TapFeedback extends StatefulWidget {
  const TapFeedback({
    super.key,
    required this.child,
    this.onTap,
    this.onLongPress,
    this.scaleFactor,
    this.opacity,
    this.overlayMode,
    this.overlayStrength,
    this.backgroundColor,
    this.shapeBorder,
    this.borderRadius,
    this.shape,
    this.releaseSpring,
    this.behavior = HitTestBehavior.opaque,
  });

  final Widget child;
  final VoidCallback? onTap;
  final VoidCallback? onLongPress;
  final double? scaleFactor;
  final double? opacity;
  final TapFeedbackOverlayMode? overlayMode;
  final double? overlayStrength;
  final Color? backgroundColor;
  final ShapeBorder? shapeBorder;
  final BorderRadius? borderRadius;
  final BoxShape? shape;
  final SpringDescription? releaseSpring;
  final HitTestBehavior behavior;

  @override
  State<TapFeedback> createState() => _TapFeedbackState();
}

class _TapFeedbackState extends State<TapFeedback>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late Animation<double> _scaleAnimation;
  late Animation<double> _opacityAnimation;

  bool get _enabled => widget.onTap != null || widget.onLongPress != null;

  TapFeedbackThemeData? get _theme => TapFeedbackTheme.maybeOf(context);

  double get _scaleFactor {
    return widget.scaleFactor ?? _theme?.scaleFactor ?? 0.96;
  }

  double get _opacity {
    return widget.opacity ?? _theme?.opacity ?? 1.0;
  }

  TapFeedbackOverlayMode get _overlayMode {
    return widget.overlayMode ??
        _theme?.overlayMode ??
        TapFeedbackOverlayMode.none;
  }

  double get _overlayStrength {
    return widget.overlayStrength ?? _theme?.overlayStrength ?? 0.12;
  }

  Color? get _backgroundColor {
    return widget.backgroundColor ?? _theme?.backgroundColor;
  }

  ShapeBorder? get _shapeBorder {
    return widget.shapeBorder ?? _theme?.shapeBorder;
  }

  SpringDescription get _releaseSpring {
    return widget.releaseSpring ??
        _theme?.releaseSpring ??
        const SpringDescription(mass: 1.0, stiffness: 300, damping: 22);
  }

  bool _isLightBackground(Color baseColor) {
    return baseColor.computeLuminance() > 0.1;
  }

  double _resolveOverlayStrength(Color baseColor) {
    final strength = _overlayStrength;
    if (!_isLightBackground(baseColor) && strength < 0.30) {
      return 0.30;
    }
    return strength;
  }

  Color _deriveOverlayColor(Color baseColor, double strength) {
    return _isLightBackground(baseColor)
        ? Colors.black.withOpacity(strength)
        : Colors.white.withOpacity(strength);
  }

  @override
  void initState() {
    super.initState();
    _controller = AnimationController.unbounded(vsync: this, value: 0.0);
    _setDefaultAnimations();
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _updateAnimations();
  }

  @override
  void didUpdateWidget(covariant TapFeedback oldWidget) {
    super.didUpdateWidget(oldWidget);
    _updateAnimations();
  }

  void _updateAnimations() {
    _scaleAnimation = Tween<double>(begin: 1.0, end: _scaleFactor).animate(_controller);
    _opacityAnimation = Tween<double>(begin: 1.0, end: _opacity).animate(_controller);
  }

  void _setDefaultAnimations() {
    _scaleAnimation = Tween<double>(begin: 1.0, end: 0.96).animate(_controller);
    _opacityAnimation = Tween<double>(begin: 1.0, end: 1.0).animate(_controller);
  }

  void _press() {
    if (!_enabled) return;
    _controller.value = 1.0;
  }

  void _release() {
    if (!_enabled) return;
    _controller.animateWith(
      SpringSimulation(_releaseSpring, _controller.value, 0.0, 0.0),
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    if (!_enabled) {
      return widget.child;
    }

    return GestureDetector(
      behavior: widget.behavior,
      onTap: widget.onTap,
      onLongPress: widget.onLongPress,
      onTapDown: (_) => _press(),
      onTapUp: (_) => _release(),
      onTapCancel: _release,
      child: AnimatedBuilder(
        animation: _controller,
        child: widget.child,
        builder: (context, child) {
          Widget result = child!;
          final progress = _controller.value.clamp(0.0, 1.0).toDouble();
          final overlayMode = _overlayMode;
          final useOverlay =
              overlayMode == TapFeedbackOverlayMode.auto && progress > 0.0;

          result = Opacity(
            opacity: _opacityAnimation.value.clamp(0.0, 1.0).toDouble(),
            child: result,
          );

          if (useOverlay) {
            final baseColor =
                _backgroundColor ?? Theme.of(context).colorScheme.surface;
            final overlayStrength = _resolveOverlayStrength(baseColor);
            final overlayColor = _deriveOverlayColor(
              baseColor,
              (overlayStrength * progress).clamp(0.0, 1.0).toDouble(),
            );
            final shapeBorder = _shapeBorder;

            result = Container(
              foregroundDecoration: shapeBorder != null
                  ? ShapeDecoration(color: overlayColor, shape: shapeBorder)
                  : BoxDecoration(
                      color: overlayColor,
                      borderRadius: widget.shape == BoxShape.circle
                          ? null
                          : widget.borderRadius,
                      shape: widget.shape ?? BoxShape.rectangle,
                    ),
              child: result,
            );
          }

          return Transform.scale(
            scale: _scaleAnimation.value,
            child: result,
          );
        },
      ),
    );
  }
}
```

## 全局配置用法

如果希望一个 app 里所有 `TapFeedback` 默认参数一致，可以在 app 入口包一层：

```dart
TapFeedbackTheme(
  data: const TapFeedbackThemeData(
    scaleFactor: 0.96,
    opacity: 1.0,
    releaseSpring: SpringDescription(
      mass: 1.0,
      stiffness: 300,
      damping: 22,
    ),
  ),
  child: MaterialApp(...),
)
```

注意：这只会影响已经使用 `TapFeedback` 的地方，不会让没接入的按钮自动生效。

## 安全替换示例

修改前：

```dart
GestureDetector(
  onTap: openDetail,
  child: ProductCard(product: product),
)
```

修改后：

```dart
TapFeedback(
  onTap: openDetail,
  scaleFactor: 0.99,
  opacity: 1.0,
  overlayMode: TapFeedbackOverlayMode.auto,
  overlayStrength: 0.12,
  backgroundColor: Colors.white,
  child: ProductCard(product: product),
)
```

如果原来的 `GestureDetector` 还有拖拽、缩放、横滑、双击等回调，不要自动替换。

## 校验命令

1. 对改过的 Dart 文件运行 `dart format`。
2. 如果环境里有 Flutter，运行 `flutter analyze`。
3. 如果项目有相关 widget test，运行相关测试。
4. 检查 formatter 和 analyzer 输出，确认没有误改 API 或破坏手势行为。
