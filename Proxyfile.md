SwiftPM does not support `@IBDesignables` directly from Frameworks.

You'll need to use a proxy for using the Designables.



Proxy file:
```swift
@IBDesignable class UIGradientViewProxy: UIGradientView {}
@IBDesignable class UIViewRoundedProxy: UIViewRounded {}
```