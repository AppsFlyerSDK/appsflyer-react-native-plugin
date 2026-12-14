---
id: F-050
name: iOS Open-URL / User-Activity RPC Forwarding
type: deepLinking
platform: ios
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
JS-side equivalents of the AppDelegate forwards, for apps that receive URLs or user activities in JS (e.g. via `Linking`) and want the SDK to attribute them.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
App-defined; most apps use the native `AppsFlyerAttribution` path (F-049) instead.

---

## Call Chain
```
AppsFlyer.handleOpenURL(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.handleOpenURL]
  → AppsFlyerSDK.call('handleOpenURL', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['handleOpenURL'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('handleOpenURL') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `handleOpenURL` (AFRPCHandleOpenURLRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.handleOpenUrl(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.handleOpenUrl]
  → AppsFlyerSDK.call('handleOpenUrl', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['handleOpenUrl'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('handleOpenUrl') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `handleOpenUrl` (AFRPCHandleOpenUrlRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.continueUserActivity(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.continueUserActivity]
  → AppsFlyerSDK.call('continueUserActivity', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['continueUserActivity'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('continueUserActivity') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `continueUserActivity` (AFRPCContinueUserActivityRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.handleLaunchOptions(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.handleLaunchOptions]
  → AppsFlyerSDK.call('handleLaunchOptions', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['handleLaunchOptions'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('handleLaunchOptions') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `handleLaunchOptions` (AFRPCHandleLaunchOptionsRequest)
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
| **Input** | `handleOpenURL/handleOpenUrl({url, options?})`, `continueUserActivity({url, activityType?})`, `handleLaunchOptions({launchOptions?})`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `handleOpenURL`: `__tests__/rpc-wire-contract.test.js`
- `handleOpenUrl`: `__tests__/rpc-wire-contract.test.js`
- `continueUserActivity`: `__tests__/expo-app-delegate.test.js`, `__tests__/rpc-wire-contract.test.js`
- `handleLaunchOptions`: `__tests__/expo-app-delegate.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- The other platform has a `null` RPC_MAP entry, so the call rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` instead of being a silent no-op — callers on shared code paths must guard with `Platform.OS` or `.catch()`.
- Two spellings (`handleOpenURL`, `handleOpenUrl`) map to two different wire methods; the difference is native-side.
- `continueUserActivity` only carries a URL string and activity type, not a full `NSUserActivity`.

---

## Dependencies
```mermaid
flowchart LR
    F050["F-050 · iOS Open-URL / User-Activity RPC Forwarding"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
