---
id: F-043
name: iOS Purchase Revenue Validation Info Callback
type: purchaseValidation
platform: ios
status: active
last_verified: 2026-12-14
depends_on: ["F-040"]
---

## Business Purpose
Delivers StoreKit purchase-revenue validation info (or an error) from the iOS Purchase Connector to JS.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Register with `OnReceivePurchaseRevenueValidationInfo(cb)` before observation starts; fires on each native `didReceivePurchaseRevenueValidationInfo:error:` delegate callback.

---

## Call Chain
```
AppsFlyerPurchaseConnector.OnReceivePurchaseRevenueValidationInfo(cb)   [index.ts]
  → NativeEventEmitter(PCAppsFlyer).addListener("onDidReceivePurchaseRevenueValidationInfo")
PurchaseConnector delegate → PCAppsFlyer didReceivePurchaseRevenueValidationInfo:error:   [ios/PCAppsFlyer.m]
  → sendEventWithName(..., {validationInfo, error?{localizedDescription, domain, code}})
    → JS: info.error ? cb(undefined, info.error) : cb(JSON.stringify(info), undefined)
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `PurchaseConnector/models/ios_errors.ts` | `IosError` model (not used to parse the event) |

---

## Input / Output
| | |
|--|--|
| **Input** | `OnReceivePurchaseRevenueValidationInfo = (validationInfo?: Map<string, any>, error?: IosError) => void`. |
| **Output** | `EmitterSubscription`. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- The success argument is `JSON.stringify(info)` — a string containing the whole `{validationInfo}` body — while the type promises a `Map`.
- The error argument is the raw dictionary, not an `IosError` instance.
- On Android the native module never emits this event.

---

## Dependencies
```mermaid
flowchart LR
    F043["F-043 · iOS Purchase Revenue Validation Info Callback"]:::purchaseValidation
    F043 -->|"results come from the created connector"| F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
