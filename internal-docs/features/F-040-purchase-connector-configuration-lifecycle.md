---
id: F-040
name: Purchase Connector Configuration & Observation Lifecycle
type: purchaseValidation
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-039"]
---

## Business Purpose
Creates the native Purchase Connector with the app's choice of logging subscriptions, in-app purchases and sandbox mode, then starts/stops transaction observation. This is how apps get purchase revenue reported and validated without wiring each billing callback themselves.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
After AppsFlyer `init()`: `AppsFlyerPurchaseConnector.create(AppsFlyerPurchaseConnectorConfig.setConfig({...}))`, register result listeners (F-042/F-043), then `startObservingTransactions()`.

---

## Call Chain
```
AppsFlyerPurchaseConnector.create(config)                     [index.ts]
  → !config → throw MissingConfigurationException             [PurchaseConnector/models/missing_configuration_exception.ts]
  → NativeModules.PCAppsFlyer.create(config)
    → Android: PCAppsFlyerModule.create(ReadableMap)          [includeConnector/PCAppsFlyerModule.java]
      → already created → Log.e, return (no error to JS)
      → new ConnectorWrapper(context, logSubscriptions, logInApps, sandbox, arsListener, viapListener)   [ConnectorWrapper.kt]
        → PurchaseClient.Builder(context, Store.GOOGLE).setSandbox().logSubscriptions().autoLogInApps()…build()
      → storeKitVersion → logged as ignored on Android
    → iOS: PCAppsFlyer.create:resolver:rejecter:               [ios/PCAppsFlyer.m]
      → connector != nil → reject("Connector already configured")
      → [PurchaseConnector shared]; setPurchaseRevenueDelegate/DataSource:self; setIsSandbox; setStoreKitVersion (F-041); setAutoLogPurchaseRevenue(options)
      → resolve(nil)

AppsFlyerPurchaseConnector.startObservingTransactions() / stopObservingTransactions()   [index.ts]
  → Android: PCAppsFlyerModule → connectorWrapper == null ? Log.e : ConnectorWrapper.start/stopObservingTransactions
  → iOS: PCAppsFlyer → connector == nil ? reject("Connector not configured…") : [connector start/stopObservingTransactions]; resolve
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyerPurchaseConnector` object, `AppsFlyerPurchaseConnectorConfig`, `StoreKitVersion`; talks to legacy `NativeModules.PCAppsFlyer` (not the TurboModule) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Android PC bridge module (`@ReactMethod`s, `sendEvent` via `RCTDeviceEventEmitter`) |
| `android/src/main/includeConnector/com/appsflyer/reactnative/ConnectorWrapper.kt` | Wraps `PurchaseClient.Builder(context, Store.GOOGLE)`; converts results to maps |
| `android/src/main/excludeConnector/com/appsflyer/reactnative/PCAppsFlyerModule.java` | Stub compiled when PC is disabled: only `addListener`/`removeListeners` |
| `ios/PCAppsFlyer.m` | `#if __has_include(<PurchaseConnector/PurchaseConnector.h>)` real module, otherwise a no-op stub |
| `PurchaseConnector/models/missing_configuration_exception.ts` | Thrown by `create()` with no config |

---

## Input / Output
| | |
|--|--|
| **Input** | `PurchaseConnectorConfig { logSubscriptions: boolean; logInApps: boolean; sandbox: boolean; storeKitVersion?: 'SK1'|'SK2' }` (`setConfig` defaults `storeKitVersion` to `SK1`). |
| **Output** | All three JS methods return `void`. iOS native methods return promises that the JS wrapper drops; Android methods return nothing. |

---

## Tests
`__tests__/purchase-connector.test.ts` (JS layer against a mocked `NativeModules.PCAppsFlyer`). No native PC tests exist.

---

## Known Limitations
- iOS `create`/`start`/`stop` reject (e.g. 'Connector not configured, did you call `create` first?') but the JS wrapper neither returns nor catches the promise, so failures surface only as unhandled promise rejections.
- Android failures (not created, disabled) are logcat-only; JS receives no signal.
- `create` is one-shot per process on both platforms; reconfiguring requires an app restart.
- With PC disabled at build time, the Android `excludeConnector` `PCAppsFlyerModule` exports no `create`/`start…`/`set…` methods, so these JS calls throw `TypeError: … is not a function` instead of the no-op the iOS stub provides.

---

## Dependencies
```mermaid
flowchart LR
    F040["F-040 · Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
    F040 -->|"needs the PC native module compiled in"| F039["F-039 · Purchase Connector Build-Time Opt-in"]:::purchaseValidation
    classDef purchaseValidation fill:#F59F00,color:#fff
```
