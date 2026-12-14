---
id: F-047
name: Conversion Data Listener (GCD)
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001", "F-004"]
---

## Business Purpose
Delivers install/re-engagement attribution data (media source, campaign, `is_first_launch`, deferred deep link values) to the app so it can personalize onboarding or route deferred deep links.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Registered synchronously after `init()`, before `start()` (canonical order in `.claude/rules/bridge-patterns.md`). Fires after the launch request returns.

---

## Call Chain
```
AppsFlyer.registerConversionListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.registerConversionListener]
  → AppsFlyerSDK.call('registerConversionListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['registerConversionListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('registerConversionListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `registerConversionListener` (no-param dispatch entry)
    → iOS: RNTransport.call('registerConversionListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `registerConversionListener` (AFRPCRegisterConversionListenerRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.unregisterConversionListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.unregisterConversionListener]
  → AppsFlyerSDK.call('unregisterConversionListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['unregisterConversionListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('unregisterConversionListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `unregisterConversionListener` (no-param dispatch entry)
    → iOS: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`
```

Event path: native `onConversionDataSuccess` / `onConversionDataFail` → `RNAppsFlyer_rpcEvent` → `ListenerRegistry` → `callbacks.onConversionDataSuccess(data)` / `onConversionDataFail(data)`. The JS callbacks are stored before the RPC is sent (`AppsFlyerSDK.registerConversionListener`).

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
| **Input** | `ConversionCallbacks { onConversionDataSuccess?(data); onConversionDataFail?(data) }`. |
| **Output** | `Promise<void>` for registration; callbacks receive the native payload unchanged. |

---

## Tests
- `registerConversionListener`: `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`
- `unregisterConversionListener`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- `unregisterConversionListener` is unsupported on iOS (null RPC_MAP entry → rejects with `UNSUPPORTED_ON_PLATFORM`).
- Unregistering does not remove the JS callback from `ListenerRegistry`; registering again replaces it.
- The 6.x `onAppOpenAttribution` callbacks were removed (F-070); use F-048.

---

## Dependencies
```mermaid
flowchart LR
    F047["F-047 · Conversion Data Listener GCD"]:::deepLinking
    F047 -->|"registered after init"| F001["F-001 · SDK Initialization"]:::sdkCore
    F047 -->|"data arrives after the launch request"| F004["F-004 · SDK Start session launch"]:::sdkCore
    classDef deepLinking fill:#E64980,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
