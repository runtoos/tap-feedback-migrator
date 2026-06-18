# Android View Implementation

先读 `spec/effect-spec.md`。适用于 XML View、AppCompat、Material Components。

## 扫描

```bash
rg "setOnClickListener|android:onClick|Button|MaterialButton|TextInputEditText|RecyclerView|ViewHolder" app src
rg "setOnTouchListener|GestureDetector|OnGestureListener|SwipeRefreshLayout|ViewPager|MotionLayout" app src
```

## 实现优先级

1. Design System View / Button：改封装层。
2. `MaterialButton`：统一 StateListAnimator 或 touch listener。
3. RecyclerView item：改 ViewHolder 根布局。

## Kotlin 模板

```kotlin
fun View.applyTapFeedback(
    scale: Float,
    pressedAlpha: Float = 1f,
) {
    setOnTouchListener { v, event ->
        when (event.actionMasked) {
            MotionEvent.ACTION_DOWN -> {
                v.animate().scaleX(scale).scaleY(scale).alpha(pressedAlpha).setDuration(80).start()
            }
            MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
                v.animate().scaleX(1f).scaleY(1f).alpha(1f).setDuration(140).start()
            }
        }
        false
    }
}
```

## 分类映射

- 有背景按钮：`scale=0.96`，overlay `0.14`。
- 大面积入口：`scale=0.99`，overlay `0.12`。
- 输入类：不缩放；保留 `requestFocus()`。
- 无背景元素：`scale=1.0`，`alpha=0.50`。

## 平台坑

- 不覆盖已有 `RippleDrawable`，除非产品明确关闭系统 ripple。
- overlay shape 必须复用 `MaterialShapeDrawable` / background drawable 的 shape。
- `setOnTouchListener` 返回 `false`，避免吞掉 click。
- RecyclerView 复用时必须重置 scale/alpha。

## 校验

```bash
./gradlew lint
./gradlew test
./gradlew assembleDebug
```
