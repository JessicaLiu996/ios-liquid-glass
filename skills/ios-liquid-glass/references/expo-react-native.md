# Expo / React Native Liquid Glass Reference

Read this file only when working on an Expo or React Native iOS codebase. Verify exact exports and props against the project's `package.json`, installed `node_modules` types, and active Xcode/iOS SDK.

## 1. Check project prerequisites first

1. **Expo SDK and native build pipeline:** confirm the Expo SDK version (native iOS 26 / Xcode 26 glass support generally requires recent SDKs such as SDK 54+) and whether the project runs a native Dev Client / prebuild rather than a restricted runtime.
2. **Installed dependencies:** check whether `expo-glass-effect`, `expo-router`, `react-native-screens`, `expo-symbols`, and `expo-blur` are already present. Do not upgrade SDKs or rewrite navigation without approval.
3. **Native configuration:** verify `app.json` and `Info.plist` do not force legacy appearance compatibility flags (such as `UIDesignRequiresCompatibility`), and note the current deployment target.

## 2. Native-first component selection

| Surface | Preferred native path | Notes |
| --- | --- | --- |
| Bottom tab bar | `expo-router` native tabs (e.g., `NativeTabs`) + SF Symbols | Let UIKit `UITabBarController` render native Liquid Glass; keep custom JS floating docks only as iOS < 26 / iPad / Android fallbacks |
| Top navigation bar and actions | Expo Router / `react-native-screens` native Stack Header (`headerTransparent: true` + native bar button items) | Prefer system headers for back, close, right actions, and search rather than opaque JS headers blocking scroll-behind; use `GlassView` / `GlassContainer` only when a custom floating bar is required |
| Custom floating capsules, toolbars, FABs | `expo-glass-effect` (`GlassView`, `GlassContainer`) | Wraps UIKit `UIGlassEffect` / `UIGlassContainerEffect`; enable `isInteractive` on tappable controls and group neighboring buttons in `GlassContainer` with explicit `spacing` |
| Native menus, alerts, sheets | System `Alert`, `ActionSheetIOS`, `presentation: 'pageSheet' / 'formSheet'`, native SwiftUI menus | Automatically adopt Liquid Glass on iOS 26 without custom JS glass overlays |
| Icons inside glass controls | `expo-symbols` (`SymbolView`, `weight="medium"`) | Matches native tab bars on iOS; fall back to vector icons on Android |

## 3. Runtime capability checks and graceful fallbacks

Guard `GlassView` usage with runtime capability checks (matching the installed `expo-glass-effect` API, such as `isLiquidGlassAvailable()` / `isGlassEffectAPIAvailable()`) combined with live accessibility state:

1. **iOS 26+ with Reduce Transparency off:** render native `GlassView` / `GlassContainer` (`glassEffectStyle="regular"` by default; evaluate `"clear"` only over rich media after checking contrast).
2. **iOS < 26, Android, or Reduce Transparency on:** fall back cleanly to readable themed surfaces (elevated opaque/high-opacity surface + subtle border, or restrained `expo-blur` on older iOS)—never an unreadable transparent shell.
3. **Live accessibility updates:** subscribe via `AccessibilityInfo` so toggling Reduce Transparency or Reduce Motion takes effect without restarting the app.

## 4. Common React Native / Expo pitfalls

- **Plastic borders and shadows:** adding `borderWidth`, opaque `backgroundColor`, or heavy drop shadows onto `GlassView` breaks native refraction and specular edges. Keep the container background transparent and apply only layout dimensions and rounded corners (e.g., `borderRadius: 999` for capsules).
- **Clipping highlights with `overflow: 'hidden'`:** unnecessary clipping wrappers or opaque child/parent backgrounds can cut off specular rims or block backdrop sampling. Verify edges on a simulator or device.
- **Tab-switch glass flicker from content collapse:** clearing tab data and resetting a full-screen `loading` state on focus collapses scroll height to zero and triggers jarring UIKit glass resampling. Prefer stale-while-revalidate caching so content height stays stable across tab switches.
- **Scroll-behind and safe-area insets:** allow `ScrollView` / `FlatList` content to scroll behind transparent bars (`contentInsetAdjustmentBehavior="automatic"` or explicit `contentContainerStyle` insets) so refraction works while first and last items stay reachable.
- **No `GlassView` inside recycled list cells:** embedding live glass effects in scrolling rows hurts GPU performance and breaks layer hierarchy.
- **Restrained `tintColor`:** apply `tintColor` only to a single primary confirmation control (such as a primary save capsule), never across every neighboring button.
