---
id: F-033
name: Ad Revenue Logging
type: eventsAndRevenue
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Reports impression-level ad revenue from mediation networks so ad-monetized apps can measure ROAS.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
On each ad revenue callback from the mediation SDK.

---

## Call Chain
```
AppsFlyer.logAdRevenue(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.logAdRevenue]
  → AppsFlyerSDK.call('logAdRevenue', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['logAdRevenue'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('logAdRevenue'; params `mediationNetwork` → `mediationNetwork` via `androidMediationNetwork`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `logAdRevenue` (JsonRpcRequestParser.parseLogAdRevenueRequest)
    → iOS: RNTransport.call('logAdRevenue'; params `mediationNetwork` → `mediationNetwork` via `iosMediationNetwork`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `logAdRevenue` (AFRPCLogAdRevenueRequest)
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
| `index.ts` | `MEDIATION_NETWORK` frozen constants |

---

## Input / Output
| | |
|--|--|
| **Input** | `LogAdRevenueParams { monetizationNetwork; mediationNetwork; currencyIso4217Code; revenue: number; additionalParameters? }`. `index.ts` exports `MEDIATION_NETWORK` with snake_case values (`applovin_max`, …). |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `logAdRevenue`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- The js-core-plugin type declares camelCase `mediationNetwork` values (`applovinMax`, …) mapped by a `valueMap`, while this repo's `MEDIATION_NETWORK` constants are snake_case. Snake_case values fall through the `valueMap` to the transforms: identity on Android, and on iOS `iosMediationNetwork` rewrites `custom_mediation`/`direct_monetization_network`. Both spellings work today, but the TypeScript type does not accept the exported constants without a cast.
- `MEDIATION_NETWORK` lacks `googleAdManager` and `cloudX`, which js-core-plugin supports.

---

## Dependencies
```mermaid
flowchart LR
    F033["F-033 · Ad Revenue Logging"]:::eventsAndRevenue
    classDef eventsAndRevenue fill:#2B8A3E,color:#fff
```
