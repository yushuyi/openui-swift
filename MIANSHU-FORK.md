# MianShu mirror（openui-swift）

来源：thesysdev/openui @ 760f25f（Swift 包 1.3.0，MIT，见 LICENSE）。
本仓只镜像上游 Swift 运行时（根 Package.swift + packages/swift-lang + packages/libraries/intelligent-ui-swift），
保留全部产品：OpenUI / OpenUILang / OpenUIIntelligentUI。

只为在本机 Xcode 26.3 / Swift 6.2.4 能编译，改动 3 处（升级 Xcode 27 / Swift 6.4 后可弃用本仓，直接引上游 URL）：
1. Package.swift：swift-tools-version 6.4 → 6.2。
2. packages/swift-lang/Sources/OpenUIMacros/OpenUIComponentMacro.swift：去掉 MemberAttributeMacro（不再给 body 加 @_OpenUIBody）。
3. packages/swift-lang/Sources/OpenUI/API/Typed/TypedComponent.swift：去掉 @attached(memberAttribute) 与 @attached(body)，
   _typedView 里用 _OpenUIComponentBody(_owner) { view } 包一层，模拟 body 宏在 NodeHost 路径上的效果。
   限制：组件作为类型化属性 / union case 被父组件直接绘制时不经过 _typedView，缺这层包装（走 OpenUIChildren 的组件不受影响）。
