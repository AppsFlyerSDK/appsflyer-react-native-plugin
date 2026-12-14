---
id: F-049
name: iOS Native Deep-Link Entry Points (AppsFlyerAttribution)
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Universal Links and URI schemes arrive in the AppDelegate before JS has run. `AppsFlyerAttribution` is the Swift facade the AppDelegate calls; it buffers the URL / user activity until the RPC bridge is initialized, so cold-start deep links are not lost.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
AppDelegate `application(_:open:options:)`, `application(_:continue:restorationHandler:)` and `didFinishLaunchingWithOptions` (the Expo plugin injects these calls, F-069).

---

## Call Chain
```
AppDelegate → AppsFlyerAttribution.shared.handleOpen(url, options) / continueUserActivity(activity, restorationHandler)   [ios/AppsFlyerAttribution.swift]
  → bridgeReady == false → store pendingUrl+options / pendingUserActivity (latest wins)
  → bridgeReady == true  → AppsFlyerLib.shared().handleOpen / continue(...)
AppDelegate → AppsFlyerAttribution.shared.handleLaunchOptions(launchOptions) → AppsFlyerLib.shared().handleLaunchOptions (never buffered)

AppsFlyer.init() → RNAppsFlyerImpl.executeRpc("initialize") succeeds → AppsFlyerAttribution.shared.bridgeReady = true   [ios/RNAppsFlyerImpl.swift]
  → didSet → flushPending(): pendingUrl takes priority over pendingUserActivity
```

---

## Files
| File | Role |
|------|------|
| `ios/AppsFlyerAttribution.swift` | Buffering facade |
| `ios/RNAppsFlyerImpl.swift` | Sets `bridgeReady` after a successful `initialize` |
| `expo/withAppsFlyerIos.js` | Injects the three AppDelegate calls (ObjC and Swift) |
| `Docs/RN_DeepLinkIntegrate.md` | Public integration guide |

---

## Input / Output
| | |
|--|--|
| **Input** | `URL` + options dictionary, `NSUserActivity`, launch options. |
| **Output** | None to JS; the native SDK resolves the link and emits UDL (F-048). |

---

## Tests
`__tests__/expo-app-delegate.test.js` checks the Expo AppDelegate injection. No native test covers the buffer.

---

## Known Limitations
- Only one pending item is kept: a second URL before init replaces the first, and a buffered URL suppresses a buffered user activity.
- `MIGRATION.md` says the buffer flushes after `start()`. In the code it flushes when `initialize` succeeds.

---

## Dependencies
```mermaid
flowchart LR
    F049["F-049 · iOS Native Deep-Link Entry Points AppsFlyerAttribution"]:::deepLinking
    F049 -->|"buffer flushes when initialize succeeds"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef deepLinking fill:#E64980,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
