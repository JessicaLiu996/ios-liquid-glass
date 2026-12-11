# SwiftUI / UIKit Liquid Glass Reference

Read this file only when working on a native SwiftUI or UIKit codebase (or the native Swift/Objective-C layer of a cross-platform app). Verify concrete API signatures against your active Xcode SDK declarations and Apple documentation.

## 1. Prefer system components first

- **SwiftUI:** evaluate system `TabView`, `NavigationStack`, `.toolbar`, native `Menu`, `.sheet`, and `.searchable` on a Liquid Glass–capable SDK and runtime before adding custom modifiers.
- **UIKit:** evaluate `UITabBarController`, `UINavigationController`, `UIBarButtonItem`, `UISheetPresentationController`, and system menus first.
- **Remove obstructing overrides selectively:** inspect opaque custom backgrounds, manual `UINavigationBarAppearance` / `UITabBarAppearance` solid fills, or legacy `UIBlurEffect` overlays individually instead of wiping styles globally.

## 2. Add public custom glass APIs only where needed

| Need | SwiftUI capability | UIKit capability |
| --- | --- | --- |
| Custom glass material | `.glassEffect(_:in:)` with appropriate shape (e.g., `Capsule()`), style (`.regular` / `.clear`), and restrained `.tint(...)` | `UIVisualEffectView` with `UIGlassEffect` |
| Native glass buttons and touch response | `.buttonStyle(.glass)` / `.buttonStyle(.glassProminent)`; `.interactive()` for custom interactive views | System button configurations or interactive glass views per SDK declarations |
| Merging, separating, or morphing glass elements | `GlassEffectContainer(spacing:)` with `.glassEffectID(_:in:)` for coordinated transitions | `UIGlassContainerEffect` grouping adjacent glass views |

## 3. Compatibility and polish checklist

- **Availability guards:** wrap new APIs with `#available(iOS 26, *)` (matching the target SDK) and retain a clear, well-balanced appearance on older OS versions without silently raising the deployment target.
- **Preserve native interaction:** a standalone `.glassEffect` modifier does not replicate `TabView` / `UITabBarController` selection, gestures, or accessibility semantics. Prefer system navigation controls over hand-built replicas.
- **Avoid Glass-on-Glass:** never apply `.glassEffect` on top of controls or toolbars that already receive system glass appearance.
- **Respect accessibility preferences:** observe `@Environment(\.accessibilityReduceTransparency)` and `@Environment(\.accessibilityReduceMotion)` (or `UIAccessibility.isReduceTransparencyEnabled` / `isReduceMotionEnabled` in UIKit) and switch custom glass to high-contrast solid surfaces and subtle fades.
- **Scroll edges and safe areas:** allow scrolling content to extend behind navigation and tab bars for genuine refraction while maintaining safe-area insets and evaluating system scroll-edge effects where supported.
