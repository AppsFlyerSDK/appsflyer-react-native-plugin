---
id: F-045
name: Purchase Event Additional-Parameters Data Sources
type: purchaseValidation
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-040"]
---

## Business Purpose
Lets apps attach custom parameters to the purchase events the connector sends: subscription and in-app data sources on Android, StoreKit 1/2 revenue data sources on iOS.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Android: after `create()`. iOS: any time; the values are read when the connector asks its data source.

---

## Call Chain
```
Android:
AppsFlyerPurchaseConnector.setSubscriptionPurchaseEventDataSource / setInAppPurchaseEventDataSource(ds)   [index.ts]
  → !ds || typeof ds !== 'object' → throw
  → PCAppsFlyer.set…DataSource(ReadableMap) → connectorWrapper == null → Log.e "Call create() first", return   [includeConnector/PCAppsFlyerModule.java]
    → RNUtil.toMap → ConnectorWrapper.set…DataSource(map) → returned from PurchaseClient.*PurchaseEventDataSource lambda

iOS:
AppsFlyerPurchaseConnector.setPurchaseRevenueDataSource / setPurchaseRevenueDataSourceStoreKit2(ds)   [index.ts]
  → PCAppsFlyer.setPurchaseRevenueDataSource[StoreKit2]:(NSDictionary) → self.purchaseRevenue[StoreKit2]Params = ds   [ios/PCAppsFlyer.m]
    → purchaseRevenueAdditionalParametersForProducts:transactions: / …StoreKit2ForProducts: return the stored dictionary
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Android PC bridge module (`@ReactMethod`s, `sendEvent` via `RCTDeviceEventEmitter`) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/ConnectorWrapper.kt` | Wraps `PurchaseClient.Builder(context, Store.GOOGLE)`; converts results to maps |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `android/src/main/java/com/appsflyer/reactnative/RNUtil.kt` | `ReadableMap` → `Map` conversion |

---

## Input / Output
| | |
|--|--|
| **Input** | Android: `{ onNewPurchases(...) }`-shaped object typed `PurchaseEventDataSourceBase` (the function cannot cross the bridge; only plain values are kept). iOS: `{ additionalParameters?: {...} }`. |
| **Output** | `void`. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- On Android, the setters require `create()` first, so the 'apply stored params during create' branch in `PCAppsFlyerModule.create` never runs: the stored fields are only set after a connector exists.
- `PurchaseEventDataSourceBase.onNewPurchases` is a function in the TS type, but functions do not survive `ReadableMap` conversion; the data is static, not computed per purchase.
- The Android setters are not exported by the iOS module and the iOS setters are not exported on Android; calling the other platform's setter throws `TypeError` (no `Platform.OS` guard in `index.ts`).
- The iOS disabled stub (no PurchaseConnector pod) does not export `setPurchaseRevenueDataSource*`, so those calls throw `TypeError`.

---

## Dependencies
```mermaid
flowchart LR
    F045["F-045 · Purchase Event Additional-Parameters Data Sources"]:::purchaseValidation
    F045 -->|"attaches to the created connector"| F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
