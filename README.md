# iOS Liquid Glass

**Agent Skill · iOS UI Development**

Bring native Liquid Glass to your iOS app.

An Agent Skill for reviewing and upgrading SwiftUI, UIKit, and Expo / React Native iOS interfaces with Apple's native Liquid Glass materials and interaction behavior. It guides your coding agent through project inspection, layer boundaries, stack-specific native APIs, fallbacks, and runtime verification.

## Why use it?

A translucent background alone is not Liquid Glass. Layer hierarchy, scroll-behind refraction, touch feedback, accessibility, and older-OS fallbacks need to work together. This skill keeps glass focused on floating navigation and control layers while leaving content surfaces calm and readable.

## Example request

```text
Use $ios-liquid-glass to review this app's bottom navigation and floating headers.
Check the project stack, SDK, and deployment target first.
Prefer native controls, keep content cards free of glass,
and explain the smallest useful change before implementing it.
```

**Expected output:** an assessment of the actual codebase, clear adopt/avoid boundaries, a scoped implementation when authorized, and a report separating build checks from runtime interaction checks.

See [a review scenario and acceptance criteria](examples/navigation-review.md). This is a workflow example; this repository does not yet include a recorded app demo.

## What it helps with

- Audit native and custom tab bars, floating headers, toolbars, menus, and buttons across SwiftUI, UIKit, and Expo / React Native.
- Enforce clear **Prefer / Caution / Avoid** boundaries so content cards, list items, and Glass-on-Glass stacks stay out of your UI.
- Adopt official native capabilities (`TabView`, `glassEffect`, `UIGlassEffect`, `expo-glass-effect`, native tabs/headers) instead of faking Liquid Glass with legacy blur or plastic borders.
- Preserve scroll-behind refraction, safe-area insets, older-OS / Android fallbacks, and Reduce Transparency / Reduce Motion preferences.
- Verify real interaction quality on a simulator or device, including taps, rapid switching, and scrolling.

## Quick start

Install with the [Skills CLI](https://github.com/vercel-labs/skills), using its supported Node.js version:

```bash
npx skills add JessicaLiu996/ios-liquid-glass --skill ios-liquid-glass
```

Choose your agent, open your iOS or Expo project, and use the example request above. The installable package is [`skills/ios-liquid-glass/`](skills/ios-liquid-glass/).

For manual installation, copy that entire directory into your agent's configured skill directory. Reload skills or start a new session as required by your client. This package was prepared and checked in Codex; other clients have not been behaviorally tested.

## Requirements and limitations

- An agent that can read Agent Skills and inspect your project.
- App source code for implementation; screenshots alone support design discussion only.
- A suitable Xcode SDK and simulator or device for build and interaction checks. The skill checks actual API availability instead of silently raising the deployment target.
- Cross-platform apps (such as Expo / React Native) need a native iOS build path (e.g., Dev Client / prebuild with supported SDK); the skill does not rewrite your framework.

This is a coding workflow, not a drop-in UI library. Without a runtime environment, it can report code changes but cannot verify animation quality.

## Inside the skill

- [`skills/ios-liquid-glass/SKILL.md`](skills/ios-liquid-glass/SKILL.md): core workflow, Prefer / Caution / Avoid boundaries, visual guardrails, compatibility rules, and verification checklist.
- [`skills/ios-liquid-glass/references/swiftui-uikit.md`](skills/ios-liquid-glass/references/swiftui-uikit.md): native SwiftUI and UIKit component selection, `glassEffect` / `UIGlassEffect` capabilities, and availability checks.
- [`skills/ios-liquid-glass/references/expo-react-native.md`](skills/ios-liquid-glass/references/expo-react-native.md): Expo / React Native integration via `expo-glass-effect`, native tabs/headers, `expo-symbols`, fallbacks, and RN pitfalls.

Apple and Expo documentation links inside the skill are reference material, not a guarantee that every API is available in every project.

Created by [Jessica](https://github.com/JessicaLiu996).

## License

Skill instructions and source code are available under the [MIT License](LICENSE).
