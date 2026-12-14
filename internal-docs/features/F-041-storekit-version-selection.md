---
id: F-041
name: StoreKit Version Selection (SK1 / SK2)
type: purchaseValidation
platform: ios
status: active
last_verified: 2026-12-14
depends_on: ["F-040"]
---

## Business Purpose
Lets iOS apps choose whether the Purchase Connector observes StoreKit 1 or StoreKit 2 transactions, matching the StoreKit API the app's billing code uses.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Set in the `create()` config via `StoreKitVersion.SK1 | SK2`.

---

## Call Chain
```
AppsFlyerPurchaseConnectorConfig.setConfig({storeKitVersion}) → storeKitVersion || StoreKitVersion.SK1   [index.ts]
  → PCAppsFlyer.create(config)
    → iOS: [storeKitVersion isEqualToString:@"SK2"] ? setStoreKitVersion:AFSDKStoreKitVersionSK2 : SK1   [ios/PCAppsFlyer.m]
    → Android: PCAppsFlyerModule.create logs "storeKitVersion (…) is ignored on Android."   [includeConnector/PCAppsFlyerModule.java]
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `android/src/main/includeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Android PC bridge module (`@ReactMethod`s, `sendEvent` via `RCTDeviceEventEmitter`) |

---

## Input / Output
| | |
|--|--|
| **Input** | `storeKitVersion?: 'SK1' | 'SK2'` (anything other than `SK2` means SK1). |
| **Output** | None; affects native observation. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- Ignored on Android (logged only).

---

## Dependencies
```mermaid
flowchart LR
    F041["F-041 · StoreKit Version Selection SK1 / SK2"]:::purchaseValidation
    F041 -->|"is a field of the PC create() config"| F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
