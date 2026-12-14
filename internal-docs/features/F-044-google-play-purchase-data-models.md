---
id: F-044
name: Google Play Purchase Data Models
type: purchaseValidation
platform: android
status: active
last_verified: 2026-12-14
depends_on: ["F-042"]
---

## Business Purpose
Typed TypeScript mirrors of the Google Play Developer API objects (subscription purchase, line items, offers, prices, cancellation context, product purchase, failure data) so apps get structured validation results instead of raw maps.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Used internally by the F-042 listeners; also exported from `react-native-appsflyer` for app code.

---

## Call Chain
```
ConnectorWrapper.*.toJsonMap()   [android/src/main/includeConnector/com/appsflyer/reactnative/ConnectorWrapper.kt]
  → WritableMap event → JS listener (F-042)
    → SubscriptionValidationResult.fromJson → SubscriptionPurchase.fromJson → SubscriptionPurchaseLineItem / OfferDetails / AutoRenewingPlan / PrepaidPlan / Money / CanceledStateContext / PausedStateContext / ExternalAccountIdentifiers / SubscribeWithGoogleInfo / TestPurchase …   [PurchaseConnector/models/*.ts]
    → InAppPurchaseValidationResult.fromJson → ProductPurchase.fromJson
    → ValidationFailureData.fromJson, JVMThrowable.fromJson
```

---

## Files
| File | Role |
|------|------|
| `PurchaseConnector/index.ts` | Re-exports the models and types |
| `PurchaseConnector/models/*.ts` | One file per model (20 files) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/ConnectorWrapper.kt` | Wraps `PurchaseClient.Builder(context, Store.GOOGLE)`; converts results to maps |

---

## Input / Output
| | |
|--|--|
| **Input** | Native maps produced by `ConnectorWrapper`. |
| **Output** | Class instances. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- Field names must stay in sync by hand between `ConnectorWrapper.toJsonMap()` and the TS `fromJson` parsers; nothing checks this automatically.

---

## Dependencies
```mermaid
flowchart LR
    F044["F-044 · Google Play Purchase Data Models"]:::purchaseValidation
    F044 -->|"models parse the listener payloads"| F042["F-042 · Android Purchase Validation Result Listeners"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
