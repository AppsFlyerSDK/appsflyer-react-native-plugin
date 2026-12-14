---
id: F-062
name: Uninstall Measurement
type: platformIntegration
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Passes the push token (FCM on Android, APNs device token on iOS) so AppsFlyer can detect uninstalls with silent pushes. iOS can target the APNs sandbox.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Whenever the app obtains or refreshes its push token.

---

## Call Chain
```
AppsFlyer.updateServerUninstallToken(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.updateServerUninstallToken]
  → AppsFlyerSDK.call('updateServerUninstallToken', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['updateServerUninstallToken'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('updateServerUninstallToken') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `updateServerUninstallToken` (JsonRpcRequestParser.parseUpdateServerUninstallTokenRequest)
    → iOS: RNTransport.call('registerUninstall'; params `token` → `deviceToken`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `registerUninstall` (AFRPCRegisterUninstallRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setUseUninstallSandbox(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUseUninstallSandbox]
  → AppsFlyerSDK.call('setUseUninstallSandbox', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUseUninstallSandbox'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('setUseUninstallSandbox') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUseUninstallSandbox` (AFRPCSetUseUninstallSandboxRequest)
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
| `Docs/RN_UninstallMeasurement.md` | Public guide |

---

## Input / Output
| | |
|--|--|
| **Input** | `updateServerUninstallToken({token})` (the iOS wire method is `registerUninstall`); iOS-only `setUseUninstallSandbox({sandbox})`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `updateServerUninstallToken`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `setUseUninstallSandbox`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- `setUseUninstallSandbox` rejects with `UNSUPPORTED_ON_PLATFORM` on Android.
- The iOS token must be the hex APNs device token string; the plugin does not convert it.

---

## Dependencies
```mermaid
flowchart LR
    F062["F-062 · Uninstall Measurement"]:::platformIntegration
    classDef platformIntegration fill:#D9480F,color:#fff
```
