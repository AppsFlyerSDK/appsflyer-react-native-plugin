---
id: F-046
name: iOS Consumable Transaction Logging (StoreKit 2)
type: purchaseValidation
platform: ios
status: active
last_verified: 2026-12-14
depends_on: ["F-040"]
---

## Business Purpose
StoreKit 2 does not re-surface finished consumables to observers, so apps report each consumable transaction ID explicitly for the connector to fetch and log.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
After a StoreKit 2 consumable purchase completes.

---

## Call Chain
```
AppsFlyerPurchaseConnector.logConsumableTransaction(transactionId)   [index.ts]
  → PCAppsFlyer.logConsumableTransaction:resolver:rejecter:   [ios/PCAppsFlyer.m]
    → connector == nil → reject("Connector not configured…")
    → iOS ≥ 15: AFTransactionFetcher.fetchTransactionWithTransactionId → found ? [connector logConsumableTransaction:] resolve : reject("transaction_not_found")   [ios/AFTransactionFetcher.swift]
    → iOS < 15 → reject("ios_version_not_supported")
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `ios/AFTransactionFetcher.swift` | Looks up a StoreKit 2 `Transaction` by ID and wraps it as `AFSDKTransactionSK2` |

---

## Input / Output
| | |
|--|--|
| **Input** | `transactionId: string`. |
| **Output** | `void` in JS; the native promise is dropped. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- Native rejections (not configured, not found, iOS < 15) become unhandled promise rejections because the JS wrapper drops the promise.
- Not exported on Android or by the iOS disabled stub: calling it there throws `TypeError`.

---

## Dependencies
```mermaid
flowchart LR
    F046["F-046 · iOS Consumable Transaction Logging StoreKit 2"]:::purchaseValidation
    F046 -->|"requires a created connector"| F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
