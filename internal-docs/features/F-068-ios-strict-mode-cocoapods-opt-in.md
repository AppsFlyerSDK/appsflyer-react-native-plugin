---
id: F-068
name: iOS Strict Mode (CocoaPods opt-in)
type: platformIntegration
platform: ios
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Kids-category and privacy-strict apps must not link IDFA/AdSupport code. Strict mode swaps the pod for `AppsFlyerRPC/Strict` and defines `AFSDK_NO_IDFA=1`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Podfile global `$RNAppsFlyerStrictMode = true` before `pod install`, or Expo `shouldUseStrictMode: true`.

---

## Call Chain
```
Podfile $RNAppsFlyerStrictMode = true
  → react-native-appsflyer.podspec: s.dependency 'AppsFlyerRPC/Strict', '7.0.13'; GCC_PREPROCESSOR_DEFINITIONS += AFSDK_NO_IDFA=1
  → otherwise s.dependency 'AppsFlyerRPC', '7.0.13' (with a hint printed when the variable is undefined)
Expo: withAppsFlyerIos.withPodfile → mergeContents('$RNAppsFlyerStrictMode=…', anchor 'use_expo_modules!')   [expo/withAppsFlyerIos.js]
```

---

## Files
| File | Role |
|------|------|
| `react-native-appsflyer.podspec` | Strict / non-strict dependency switch |
| `expo/withAppsFlyerIos.js` | Podfile injection |

---

## Input / Output
| | |
|--|--|
| **Input** | Build flag. |
| **Output** | Which AppsFlyerRPC subspec is linked. |

---

## Tests
No test covers the podspec switch.

---

## Known Limitations
- Build-time only: switching needs `pod install` and a rebuild.
- The Expo injection skips Podfiles that already contain the variable, and only logs an error for malformed Podfiles.

---

## Dependencies
```mermaid
flowchart LR
    F068["F-068 · iOS Strict Mode CocoaPods opt-in"]:::platformIntegration
    classDef platformIntegration fill:#D9480F,color:#fff
```
