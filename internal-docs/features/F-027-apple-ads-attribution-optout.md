---
id: F-027
name: Apple Search Ads / Apple Ads Attribution Opt-out
type: privacyAndConsent
platform: ios
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Turns off Apple Search Ads (ASA) / Apple Ads attribution collection on iOS.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Before `start()`.

---

## Call Chain
```
AppsFlyer.setDisableCollectASA(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setDisableCollectASA]
  → AppsFlyerSDK.call('setDisableCollectASA', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setDisableCollectASA'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('setDisableCollectASA') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setDisableCollectASA` (AFRPCSetDisableCollectASARequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setDisableAppleAdsAttribution(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setDisableAppleAdsAttribution]
  → AppsFlyerSDK.call('setDisableAppleAdsAttribution', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setDisableAppleAdsAttribution'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('setDisableAppleAdsAttribution') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setDisableAppleAdsAttribution` (AFRPCSetDisableAppleAdsAttributionRequest)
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
| **Input** | `{ disable: boolean }` for both setters. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `setDisableCollectASA`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `setDisableAppleAdsAttribution`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- The other platform has a `null` RPC_MAP entry, so the call rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` instead of being a silent no-op — callers on shared code paths must guard with `Platform.OS` or `.catch()`.
- Two overlapping setters exist; the difference between them is native SDK behavior not documented in this repo — `> TODO:` confirm with the iOS SDK docs.

---

## Dependencies
```mermaid
flowchart LR
    F027["F-027 · Apple Search Ads / Apple Ads Attribution Opt-out"]:::privacyAndConsent
    classDef privacyAndConsent fill:#1098AD,color:#fff
```
