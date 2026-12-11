---
name: ios-liquid-glass
description: Review, adopt, and refine Apple's native Liquid Glass visuals and interactions in iOS apps built with SwiftUI, UIKit, or Expo / React Native. Use for explicit requests involving Liquid Glass UI, native glass tab bars, floating headers, toolbars, glass buttons, or related control upgrades in existing or new apps. Inspect project compatibility first, prefer system and official native capabilities, and preserve fallbacks.
license: MIT
---

# Native iOS Liquid Glass

Treat material and interaction as one system: transparency, refraction, specular highlights, and floating depth must work with touch response, continuous morphing, and state transitions. Keep navigation and floating controls expressive while content stays stable and readable. Do not inherit a particular app's name, colors, tab count, or business structure.

## 1. Match the requested scope

- **Review or discussion:** inspect the project and report findings, adopt/avoid boundaries, and scoped options without modifying product code.
- **Existing app:** change only authorized screens and controls, preserving navigation and business structure.
- **New app:** choose suitable native components from the start; do not invent a migration phase.
- Carry forward established goals and authorization. Do not introduce repeated approval loops after implementation is authorized; ask only about unresolved product tradeoffs that materially affect the result.

## 2. Inspect the real project and load the matching reference

Read project instructions and establish four facts before editing:

1. **UI stack:** pure native SwiftUI / UIKit, or the native iOS layer of a cross-platform framework (such as Expo / React Native).
2. **Tooling and compatibility:** available Xcode / iOS SDK, deployment target, runtime OS/device, and existing availability branches.
3. **Current controls:** whether tab bars, navigation headers, toolbars, menus, buttons, and sheets are system components or custom JS/drawn views.
4. **Obstructing styles:** opaque backgrounds, legacy blur layers, hard borders, or appearance overrides that block native refraction.

Without source code, state clearly that only design and implementation guidance is possible; never claim confirmed stack details from screenshots. Do not rewrite an entire cross-platform framework solely for a visual effect.

Once the stack is confirmed, read only the matching reference file:

- **SwiftUI / UIKit native projects:** [references/swiftui-uikit.md](references/swiftui-uikit.md)
- **Expo / React Native projects:** [references/expo-react-native.md](references/expo-react-native.md)

## 3. Where to use—and where to avoid—Liquid Glass

Liquid Glass is a **material container for floating control layers**, not a general card skin or content icon style. Enforce these three tiers:

| Tier | Appropriate surfaces | Rule |
| --- | --- | --- |
| **Prefer** | Floating tab bars, floating header buttons (back, close, action capsules), floating editing toolbars, primary FABs, floating search bars, native menus/popovers/sheet headers | Float above scrolling content; prefer system components or official native glass containers |
| **Use with caution** | Floating control capsules over busy photography, dark starry canvases, or high-contrast charts | Verify legibility in light and dark modes; evaluate `regular` vs. `clear` and contrast carefully |
| **Avoid** | Reading cards, long list rows, inline form buttons, activity tag grids, goal/badge content icons, **glass stacked on glass (Glass-on-Glass)**, and glass embedded inside recycled scroll cells | Keep content surfaces solid and calm; never stack glass layers or degrade scroll performance |

## 4. Visual and interaction guardrails

1. **Never pass off legacy blur as Liquid Glass:** `BlurView` / `UIBlurEffect` or translucent solid fills belong strictly to fallback branches (**iOS < 26, Android, or Reduce Transparency**), not as the native Liquid Glass implementation.
2. **Do not add hard borders or heavy shadows to native glass:** native glass renders its own specular rim and depth; adding a `1px` solid border or dark drop shadow makes it look like cheap plastic. Use concentric rounded shapes (capsule, circle, or generous corner radii).
3. **Use `tint` sparingly:** keep glass clear/neutral by default. Apply a brand `tint` only to a **single highest-priority primary action** (such as a primary save capsule), never across an entire row of buttons.
4. **Let content scroll behind glass while keeping safe areas unobstructed:** if scrolling content is clipped outside the bar, glass has nothing to refract and looks flat gray. Allow content to pass behind floating bars while preserving top/bottom safe-area insets so first and last items remain fully reachable.
5. **Pair with balanced symbols and quiet idle states:** prefer optically balanced **SF Symbols** (e.g., `medium` weight) inside glass controls rather than ultra-thin wireframes or cluttered multicolor badges. Animate only on taps, transitions, morphing, or expansion—keep idle glass still.
6. **Group adjacent glass controls in a container:** place neighboring or morphing glass elements inside a shared native container (`GlassEffectContainer` / `GlassContainer`) rather than overlapping isolated glass views.

## 5. Implementation and compatibility

- Complete one representative real screen or control first (such as a tab bar or floating header), verify it at runtime, then expand across the authorized scope.
- Reuse existing project wrappers and extract shared styles only when real repetition justifies it.
- **Do not silently raise the deployment target:** guard new APIs with runtime/compile-time availability checks so older iOS versions, Android, Reduce Transparency, and Reduce Motion degrade cleanly to readable surfaces and subtle fades.

## 6. Verification and reporting

Scale build and runtime checks to the actual change, and verify:

- The target builds and existing navigation state, swipe-back gestures, hit areas (`>= 44×44pt`), and business actions remain intact.
- **Interactive runtime verification:** test taps, rapid switching, and scrolling on a simulator or device to confirm real refraction behind bars, smooth morphing, and zero flicker or icon ghosting. **A static screenshot cannot prove interaction quality.**
- Text and icons remain legible in light mode, dark mode, and varied scrolling backgrounds, with unobstructed first/last items.
- Older-OS fallbacks, Reduce Transparency, and Reduce Motion behave predictably.

For reviews, report the verified stack, suitable control layers, customization/fallback needs, and the smallest useful first scope. For implementations, report changed files, executed build/runtime checks, and remaining limits—never claim animations are verified when no runtime check occurred.

## 7. Official references

Verify concrete API signatures and availability against current documentation and local SDK declarations:

- [Adopting Liquid Glass](https://developer.apple.com/documentation/TechnologyOverviews/adopting-liquid-glass)
- [Applying Liquid Glass to custom views](https://developer.apple.com/documentation/SwiftUI/Applying-Liquid-Glass-to-custom-views)
- [Meet Liquid Glass (WWDC25 219)](https://developer.apple.com/videos/play/wwdc2025/219/)
- [Build a SwiftUI app with the new design (WWDC25 323)](https://developer.apple.com/videos/play/wwdc2025/323/)
- [Build a UIKit app with the new design (WWDC25 284)](https://developer.apple.com/videos/play/wwdc2025/284/)
- [Expo Glass Effect (`expo-glass-effect`)](https://docs.expo.dev/versions/latest/sdk/glass-effect/)
