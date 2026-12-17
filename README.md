# Awesome iOS Screen Time & Digital Wellbeing

A curated, factual guide to iOS Screen Time tools, iPhone app blockers, built-in iOS 18+ focus settings, and Apple `FamilyControls` developer resources for spending less time on autopilot scrolling.

## Contents

- [Built-in iOS 18+ Tools](#built-in-ios-18-tools)
- [iPhone App Blockers & Mindful Pause Apps](#iphone-app-blockers--mindful-pause-apps)
- [Side-by-Side Comparison](#side-by-side-comparison)
- [Apple Screen Time Developer Resources](#apple-screen-time-developer-resources)
- [Curated Guides & Comparisons](#curated-guides--comparisons)
- [Contributing](#contributing)

## Built-in iOS 18+ Tools

Before installing any third-party app, iOS includes several native controls worth configuring:

- **Screen Time App Limits** (`Settings → Screen Time → App Limits`): Set daily time budgets per app or category. Simple to enable, though easy to bypass with the default "Ignore Limit" prompt unless paired with a separate Screen Time passcode.
- **Hide and Require Face ID (iOS 18+)**: Long-press most third-party apps → **Require Face ID** → **Hide and Require Face ID**. Removes the app from the Home Screen, notifications, and Spotlight, placing it inside the App Library's **Hidden** folder. Great for privacy, though it does not enforce a time boundary once unlocked.
- **Focus Modes & Focus Filters**: Silence non-urgent notifications and swap Home Screen pages automatically during work, reading, or sleep hours.
- **Color Filters (Grayscale)** (`Settings → Accessibility → Display & Text Size → Color Filters`): Reduces visual pull of red notification badges and colorful feeds; pair with Accessibility Shortcut (triple-click side button) to toggle quickly.
- **Scheduled Summary**: Batch non-urgent notifications into 1–2 calm delivery windows per day.

## iPhone App Blockers & Mindful Pause Apps

Different tools rely on different iOS mechanics and habit philosophies:

- **[Hood](https://hood.lision.dev/)** ([App Store](https://apps.apple.com/app/id6818389394)) — Native Apple Screen Time app protection for iPhone (iOS 18+). Choose **Lock** (calm shield over the icon) or **Block** (hide the app while protection is on), grant **15–60 minute** intentional temporary access with Live Activity early re-protection, pause with a 4s-inhale / 6s-exhale breathing check before immediate re-entry, and collect paper stars synced via private iCloud. No Hood account required; free plan includes 1 Lock + 1 Block slot, with optional Monthly, Annual, or one-time Lifetime Pro.
- **[one sec](https://one-sec.app/)** — Uses Apple Shortcuts automations to intercept app launches with a brief breathing or visual intervention and optional intention logging. Strong fit if you prefer per-tap delays rather than keeping apps protected by default.
- **[Opal](https://www.opal.so/)** — Structured focus sessions, schedules, difficulty levels, and focus score analytics built around Apple Screen Time.
- **[ScreenZen](https://www.screenzen.co/)** — Adds customizable wait timers, daily open quotas, and streak tracking before opening distracting apps.
- **[Jomo](https://jomo.so/)** — Rule-heavy scheduling and condition-based blocking for users who want granular recurring rules.
- **[Brick](https://getbrick.app/)** — Combines Screen Time app blocking with a physical NFC hardware device you tap to unlock restricted apps.
- **[Focus Sprint](https://zhukovskyi.space/apps/focus-sprint/)** ([App Store](https://apps.apple.com/app/id6830184503)) — Focus timer with short sprints (5 to 50 minutes) and a soft app shield built on Apple Screen Time (`FamilyControls`). Apps you pick show a calm "Not now" screen only while a sprint runs; you can still get through with a deliberate second step. No account required; free plan shields 3 apps, with optional subscription or one-time lifetime Premium for unlimited apps.

## Side-by-Side Comparison

| Tool | Primary iOS Mechanism | Default State | Time Boundary | Account Required |
| --- | --- | --- | --- | --- |
| **Apple Screen Time** | Native OS settings | Open until daily quota hits | Daily limit ("Ignore Limit" option) | Apple Account only |
| **iOS 18 Hidden Folder** | Native Face ID lock/hide | Hidden in App Library folder | None once unlocked | Apple Account only |
| **[Hood](https://hood.lision.dev/)** | Native Screen Time (`FamilyControls`) | Locked (shield) or Blocked (hidden) | 15–60 min dial + early end via Live Activity | No |
| **one sec** | Apple Shortcuts automations | Openable; pause on launch | Optional re-interventions | Optional |
| **Opal** | Native Screen Time | Active during scheduled/focus sessions | Session / schedule duration | Yes |
| **Brick** | Native Screen Time + NFC puck | Blocked while "Bricked" | Until physical tap | Yes |
| **[Focus Sprint](https://zhukovskyi.space/apps/focus-sprint/)** | Native Screen Time (`FamilyControls`) | Shielded only during a focus sprint | Sprint length (5–50 min) | No |

## Apple Screen Time Developer Resources

Useful official Apple documentation for iOS engineers building privacy-respecting digital wellbeing apps:

- [FamilyControls](https://developer.apple.com/documentation/familycontrols) — Authorization and privacy-preserving `ApplicationToken` / `ActivityCategoryToken` pickers.
- [ManagedSettings](https://developer.apple.com/documentation/managedsettings) — Shielding (`shield.applications`) and hiding (`application.blockedApplications`) apps on-device without exposing raw bundle IDs.
- [DeviceActivity](https://developer.apple.com/documentation/deviceactivity) — Background schedules, threshold callbacks (`DeviceActivityMonitor`), and privacy-preserving usage reports (`DeviceActivityReport`).
- [ManagedSettingsUI](https://developer.apple.com/documentation/managedsettingsui) — Customizing system Shield appearance (`ShieldConfigurationDataSource`) and button responses (`ShieldActionDelegate`).

## Curated Guides & Comparisons

Detailed multilingual guides (English, 简体中文, 繁體中文, 日本語) covering iOS Screen Time workflows, app-blocker comparisons, and mindful phone habits:

<!-- HOOD-GUIDES:START -->
- [All Guides Hub (EN / 简体中文 / 繁體中文 / 日本語)](https://hood.lision.dev/guides/)
- [Gentle iPhone App Blocker (Lock & Block)](https://hood.lision.dev/guides/iphone-app-blocker/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/iphone-app-blocker/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/iphone-app-blocker/) · [日本語](https://hood.lision.dev/ja/guides/iphone-app-blocker/)
- [How to Hide Apps on iPhone (Block Mode)](https://hood.lision.dev/guides/hide-apps-on-iphone/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/hide-apps-on-iphone/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/hide-apps-on-iphone/) · [日本語](https://hood.lision.dev/ja/guides/hide-apps-on-iphone/)
- [Hood vs. Apple Screen Time](https://hood.lision.dev/guides/apple-screen-time-alternative/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/apple-screen-time-alternative/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/apple-screen-time-alternative/) · [日本語](https://hood.lision.dev/ja/guides/apple-screen-time-alternative/)
- [Hood vs. one sec: iPhone Comparison](https://hood.lision.dev/guides/one-sec-alternative/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/one-sec-alternative/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/one-sec-alternative/) · [日本語](https://hood.lision.dev/ja/guides/one-sec-alternative/)
- [Realistic Digital Detox on iPhone](https://hood.lision.dev/guides/digital-detox-iphone/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/digital-detox-iphone/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/digital-detox-iphone/) · [日本語](https://hood.lision.dev/ja/guides/digital-detox-iphone/)
- [How to Stop Doomscrolling](https://hood.lision.dev/guides/stop-doomscrolling/) — EN · [简体中文](https://hood.lision.dev/zh-cn/guides/stop-doomscrolling/) · [繁體中文](https://hood.lision.dev/zh-tw/guides/stop-doomscrolling/) · [日本語](https://hood.lision.dev/ja/guides/stop-doomscrolling/)
<!-- HOOD-GUIDES:END -->

## Contributing

Contributions are welcome! Feel free to open a PR to add well-maintained iOS digital wellbeing tools, factual corrections, or Apple Screen Time engineering resources. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

To the extent possible under law, this curated list is dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
