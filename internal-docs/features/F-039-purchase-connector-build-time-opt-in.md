---
id: F-039
name: Purchase Connector Build-Time Opt-in
type: purchaseValidation
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
The Purchase Connector (automatic store-transaction observation and validation) is an optional native dependency. Apps opt in at build time so apps that do not use it do not ship Google Play Billing / StoreKit observer code.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Build configuration: Android Gradle property `appsflyer.enable_purchase_connector=true` (e.g. in `gradle.properties`); iOS Podfile global `$AppsFlyerPurchaseConnector = true` before `pod install`. Expo apps set `shouldUsePurchaseConnector: true` (F-069).

---

## Call Chain
```
Android:
gradle.properties appsflyer.enable_purchase_connector=true
  → android/build.gradle: includeConnector = project.property(...).toBoolean()
    → sourceSets.main.java.srcDirs += includeConnector ? 'src/main/includeConnector' : 'src/main/excludeConnector'
    → buildConfigField 'boolean', 'INCLUDE_CONNECTOR'
    → if (includeConnector) implementation 'com.appsflyer:purchase-connector:2.3.0'
  → PCAppsFlyerPackage registers PCAppsFlyerModule (from whichever source set compiled)   [android/src/main/common/com/appsflyer/reactnative/PCAppsFlyerPackage.java, react-native.config.js]

iOS:
Podfile $AppsFlyerPurchaseConnector = true
  → react-native-appsflyer.podspec: s.dependency 'PurchaseConnector', '7.0.2'
    → ios/PCAppsFlyer.m: #if __has_include(<PurchaseConnector/PurchaseConnector.h>) → real module
                         #else → stub whose create/start/stop resolve with a "not available" log
```

---

## Files
| File | Role |
|------|------|
| `android/build.gradle` | `includeConnector` switch, source-set selection, `purchase-connector:2.3.0` |
| `android/src/main/common/com/appsflyer/reactnative/PCAppsFlyerPackage.java` | Registers `PCAppsFlyerModule` |
| `android/src/main/excludeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Stub compiled when PC is disabled: only `addListener`/`removeListeners` |
| `react-native-appsflyer.podspec` | `$AppsFlyerPurchaseConnector` → `PurchaseConnector` 7.0.2 pod |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `Docs/RN_PurchaseConnector.md` | Public setup guide |

---

## Input / Output
| | |
|--|--|
| **Input** | Build flags only. |
| **Output** | Which native PC module is compiled in. |

---

## Tests
`__tests__/bump-native-deps.test.js` covers the native version pins; no test exercises the build switch itself.

---

## Known Limitations
- With PC disabled at build time, the Android `excludeConnector` `PCAppsFlyerModule` exports no `create`/`start…`/`set…` methods, so these JS calls throw `TypeError: … is not a function` instead of the no-op the iOS stub provides.
- PC is versioned separately from the core SDK (`purchase-connector` 2.3.0 on Android, `PurchaseConnector` 7.0.2 on iOS).

---

## Dependencies
```mermaid
flowchart LR
    F039["F-039 · Purchase Connector Build-Time Opt-in"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
