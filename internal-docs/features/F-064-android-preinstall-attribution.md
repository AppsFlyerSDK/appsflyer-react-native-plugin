---
id: F-064
name: Android Pre-install Attribution
type: platformIntegration
platform: android
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Attributes installs of apps preloaded by OEMs or carriers, and lets the app ask whether it is a pre-installed build.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Before the first `start()`.

---

## Call Chain
```
AppsFlyer.setPreinstallAttribution(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setPreinstallAttribution]
  → AppsFlyerSDK.call('setPreinstallAttribution', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setPreinstallAttribution'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setPreinstallAttribution') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setPreinstallAttribution` (JsonRpcRequestParser.parseSetPreinstallAttributionRequest)
    → iOS: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.isPreInstalledApp(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.isPreInstalledApp]
  → AppsFlyerSDK.call('isPreInstalledApp', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['isPreInstalledApp'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('isPreInstalledApp') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `isPreInstalledApp` (no-param dispatch entry)
    → iOS: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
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

---

## Input / Output
| | |
|--|--|
| **Input** | `setPreinstallAttribution({mediaSource, campaign?, siteId?})`; `isPreInstalledApp()` takes none. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). `isPreInstalledApp` resolves a boolean. |

---

## Tests
- `setPreinstallAttribution`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `isPreInstalledApp`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- The other platform has a `null` RPC_MAP entry, so the call rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` instead of being a silent no-op — callers on shared code paths must guard with `Platform.OS` or `.catch()`.

---

## Dependencies
```mermaid
flowchart LR
    F064["F-064 · Android Pre-install Attribution"]:::platformIntegration
    classDef platformIntegration fill:#D9480F,color:#fff
```
