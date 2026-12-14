---
id: F-069
name: Expo Config Plugin
type: platformIntegration
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-049"]
---

## Business Purpose
Lets Expo (prebuild / CNG) apps integrate the plugin without editing native projects: it injects the iOS AppDelegate deep-link forwards, sets the strict-mode and Purchase Connector build flags, and can resolve Android backup-rule manifest conflicts.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
`expo prebuild` with `["react-native-appsflyer", {shouldUseStrictMode?, shouldUsePurchaseConnector?, preferAppsFlyerBackupRules?}]` in `app.json` plugins.

---

## Call Chain
```
app.plugin.js → expo/withAppsFlyer.js(config, {shouldUseStrictMode, shouldUsePurchaseConnector, preferAppsFlyerBackupRules})
  → withAppsFlyerIos   [expo/withAppsFlyerIos.js]
    → withPodfile: insert $RNAppsFlyerStrictMode / $AppsFlyerPurchaseConnector after 'use_expo_modules!'
    → withAppsFlyerAppDelegate: insert AppsFlyerAttribution.shared.handleLaunchOptions / handleOpen / continueUserActivity (ObjC or Swift AppDelegate)
  → withAppsFlyerAndroid   [expo/withAppsFlyerAndroid.js]
    → shouldUsePurchaseConnector → withGradleProperties: appsflyer.enable_purchase_connector=true
    → preferAppsFlyerBackupRules → withAndroidManifest: add xmlns:tools, tools:replace for android:dataExtractionRules / fullBackupContent, clean stale tools:replace entries
```

---

## Files
| File | Role |
|------|------|
| `app.plugin.js` | Expo plugin entry |
| `expo/withAppsFlyer.js` | Composes the iOS and Android mods |
| `expo/withAppsFlyerIos.js` | Podfile + AppDelegate mods |
| `expo/withAppsFlyerAndroid.js` | gradle.properties + manifest mods |
| `Docs/RN_ExpoInstallation.md` | Public guide |
| `Docs/RN_ExpoDeepLinkIntegration.md` | Public guide |

---

## Input / Output
| | |
|--|--|
| **Input** | Plugin options (all default `false`). |
| **Output** | Modified native project files at prebuild time. |

---

## Tests
`__tests__/expo-app-delegate.test.js` (AppDelegate injection) and `__tests__/expo-android-backup-rules.test.js` (manifest backup rules). The Podfile and gradle.properties mods are untested.

---

## Known Limitations
- Plugin identity reporting (F-006) detects Expo at runtime from `NativeModules.ExponentConstants`, not from this config plugin.
- Existing Podfile/gradle entries are never updated: changing an option after the first prebuild needs a clean prebuild.

---

## Dependencies
```mermaid
flowchart LR
    F069["F-069 · Expo Config Plugin"]:::platformIntegration
    F069 -->|"injects the AppsFlyerAttribution AppDelegate calls"| F049["F-049 · iOS Native Deep-Link Entry Points AppsFlyerAttribution"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
    classDef platformIntegration fill:#D9480F,color:#fff
```
