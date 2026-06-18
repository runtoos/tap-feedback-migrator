---
name: tap-feedback-migrator
description: 点击反馈迁移 skill。当用户要求给 app 或前端项目添加统一点击反馈、按压效果、触摸反馈、TapFeedback，或希望 AI 自动识别并包装可点击区域时使用。此 skill 会扫描项目技术栈，按 spec/effect-spec.md 的平台无关规范分类可点击区域，并按对应平台实现文件接入反馈。不处理震动。
---

# 点击反馈迁移器

这个 skill 用来给 app 或前端项目接入统一“按下去有反馈”的效果。它不是安装后自动生效的插件，而是让 AI 扫描代码，把安全的可点击区域迁移到对应技术栈的点击反馈实现。

## 必须读取

所有任务先读：

- `spec/effect-spec.md`：唯一效果规范，包含参数表、叠色规则、安全拦截、分类流程、动画时序、fallback 伪代码。

按技术栈再读：

- Flutter：`platforms/flutter/implementation.md`。
- Web / React / Vue：`platforms/web/implementation.md`。
- React Native：`platforms/react-native/implementation.md`。
- SwiftUI：`platforms/swiftui/implementation.md`。
- UIKit：`platforms/uikit/implementation.md`。
- Jetpack Compose：`platforms/compose/implementation.md`。
- Android View：`platforms/android-view/implementation.md`。

示例按需读取：

- `platforms/flutter/examples/gesture-card.md`
- `platforms/flutter/examples/list-entry.md`
- `platforms/flutter/examples/material-components.md`
- `platforms/flutter/examples/text-field-focus.md`
- `platforms/flutter/examples/complex-gesture-skip.md`

如果识别到的技术栈没有对应 `platforms/<stack>/implementation.md`，按 `spec/effect-spec.md` 的 fallback 伪代码，用该平台原生能力实现等价反馈，并在最终输出中说明实现方式。

## 工作流程

1. 识别技术栈：`pubspec.yaml + lib/` 是 Flutter；`package.json + React` 是 React Web 或 React Native；`Package.swift` / `.xcodeproj` 是 SwiftUI 或 UIKit；`build.gradle + Compose` 是 Jetpack Compose；`package.json + Vue` 是 Vue。
2. 读取 `spec/effect-spec.md`，确认是否适用、如何安全拦截、如何分类、每类参数是什么。
3. 读取对应平台实现文件，使用该平台的扫描命令、组件模板和校验命令。
4. 检查项目是否已有统一点击反馈组件，例如 `TapFeedback`、`Pressable`、`AppTap`、`ButtonStyle`、`AppButton`、`Clickable`。
5. 没有可复用组件时，按平台实现文件新增公共反馈组件。
6. 对每个候选点按 spec 先安全拦截，再判断嵌套关系，最后分类迁移。
7. 修改后运行平台实现文件要求的格式化、静态检查和相关测试。
8. 最后按“已迁移 / 需要人工检查 / 已跳过”三段输出结果；没有安全迁移目标时明确说明，不要为了有改动而硬改。

## 最终输出

- **已迁移**：文件、改动类型、技术栈、使用参数。
- **需要人工检查**：文件、行号、原因、建议方案。
- **已跳过**：文件、原因。
- 新增或复用了哪个反馈组件。
- 跑了哪些校验命令，结果是否通过。
