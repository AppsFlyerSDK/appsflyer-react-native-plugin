---
id: F-042
name: Android Purchase Validation Result Listeners
type: purchaseValidation
platform: android
status: active
last_verified: 2026-12-14
depends_on: ["F-040"]
---

## Business Purpose
Delivers Google Play subscription and in-app purchase validation results (success maps keyed by purchase token, or failures) to JS so apps can unlock content or react to fraud.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Register before `startObservingTransactions()`; events fire whenever the native `PurchaseClient` validates a purchase.

---

## Call Chain
```
AppsFlyerPurchaseConnector.onSubscriptionValidationResultSuccess / …Failure / onInAppValidationResultSuccess / …Failure(cb)   [index.ts]
  → typeof cb !== 'function' → throw Error
  → addValidationListener(eventName, parse, cb) → NativeEventEmitter(PCAppsFlyer).addListener(eventName) → EmitterSubscription

ConnectorWrapper listeners (SubscriptionPurchaseValidationResultListener / InAppPurchaseValidationResultListener)   [ConnectorWrapper.kt]
  → onResponse(Map) → toJsonMap() → arsListener/viapListener.onResponse   [includeConnector/PCAppsFlyerModule.java]
    → handleSuccess → sendEvent("subscriptionValidationSuccess" | "inAppPurchaseValidationSuccess", WritableMap)
      → JS: Object.entries(result) → Map<token, SubscriptionValidationResult.fromJson | InAppPurchaseValidationResult.fromJson> → cb(map)
  → onFailure(result, error) → handleError → sendEvent("…ValidationFailure", resMap.toString())
      → JS: ValidationFailureData.fromJson(stringPayload) → cb(parsed)
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Android PC bridge module (`@ReactMethod`s, `sendEvent` via `RCTDeviceEventEmitter`) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/ConnectorWrapper.kt` | Wraps `PurchaseClient.Builder(context, Store.GOOGLE)`; converts results to maps |
| `PurchaseConnector/constants/constants.ts` | Event-name constants |
| `PurchaseConnector/models/subscription_validation_result.ts / in_app_purchase_validation_result.ts / validation_failure_data.ts` | Result parsers |
| `PurchaseConnector/utils/connector_callbacks.ts` | `OnResponse<T>`, `OnFailure` callback types |

---

## Input / Output
| | |
|--|--|
| **Input** | A callback function. |
| **Output** | An `EmitterSubscription`; call `.remove()` to stop listening. Success callbacks receive `Map<string, …ValidationResult>`. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- Failure events are sent as `resMap.toString()` (a Java `Map.toString()` string, not JSON). `ValidationFailureData.fromJson` reads properties off that string, so `status`/`description` come out `undefined`.
- `OnFailure` is typed `(result: string, error?: JVMThrowable)`, but the listener calls it with one parsed `ValidationFailureData` argument (forced with `as any`).
- Parse errors are caught and `console.error`ed; the callback is not invoked.
- No iOS events exist for these names; on iOS the listeners register but never fire.

---

## Dependencies
```mermaid
flowchart LR
    F042["F-042 · Android Purchase Validation Result Listeners"]:::purchaseValidation
    F042 -->|"results come from the created connector"| F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
