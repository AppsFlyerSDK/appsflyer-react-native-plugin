---
id: F-032
name: In-App Event Logging
type: eventsAndRevenue
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Reports in-app events (purchases, registrations, levels…) with values, the core input for campaign ROI and audience building. `AFInAppEventType` provides the standard `af_*` event names.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Whenever the app performs a measurable action, after `init()` (`.claude/rules/bridge-patterns.md`: only `start`/`logEvent` require init).

---

## Call Chain
```
AppsFlyer.logEvent(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.logEvent]
  → AppsFlyerSDK.call('logEvent', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['logEvent'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('logEvent') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `logEvent` (JsonRpcRequestParser.parseLogEventRequest)
    → iOS: RNTransport.call('logEvent') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `logEvent` (AFRPCLogEventRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `AppsFlyer` = `new AppsFlyerSDK(new RNTransport(), {plugin, pluginVersion})`; re-exports the js-core-plugin API and types |
| `node_modules/@appsflyer-sdk/js-core-plugin/dist/appsflyer-sdk.js` | `AppsFlyerSDK` public method (external dependency, pinned to 7.1.0 in `package.json`) |
| `node_modules/@appsflyer-sdk/js-core-plugin/dist/generated/rpc-map.js` | Per-platform wire method name and param mapping (`RPC_MAP`) |
| `src/rn-transport.ts` | `RNTransport.call` — serializes `{method, params}`, unwraps the normalized response |
| `android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt` | Android TurboModule: executor routing, `AppsFlyerRpcHandler.execute`, response normalization |
| `ios/RNAppsFlyerImpl.swift` | iOS dispatch to `AppsFlyerRPCBridge.shared.executeJson`, response normalization |
| `index.ts` | `AFInAppEventType` constants (formerly from the legacy module `getConstants()`) |

---

## Input / Output
| | |
|--|--|
| **Input** | `LogEventParams { eventName: string; eventValues?: Record<string, unknown> | null; awaitResponse?: boolean }`. Standard names from `AFInAppEventType` (frozen object in `index.ts`). |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). Without `awaitResponse`, resolution means the event was accepted onto the send queue, not delivered (`MIGRATION.md`). |

---

## Tests
- `logEvent`: `__tests__/compatibility.test.js`, `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

`__tests__/compatibility.test.js` also checks `AFInAppEventType` values and that the object is frozen.

---

## Known Limitations
- Android runs `logEvent` on the `rpcExecutor` pool, so concurrent `logEvent` calls are not guaranteed to reach native in call order.
- No callback-style overload exists anymore (Promise only).

---

## Dependencies
```mermaid
flowchart LR
    F032["F-032 · In-App Event Logging"]:::eventsAndRevenue
    F032 -->|"requires initialized SDK"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef eventsAndRevenue fill:#2B8A3E,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
