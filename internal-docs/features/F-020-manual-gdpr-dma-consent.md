---
id: F-020
name: Manual GDPR/DMA Consent
type: privacyAndConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Passes the user's GDPR/DMA consent state to the SDK for apps that do not use a TCF CMP, so AppsFlyer can honor consent for data usage, ads personalization and ad storage.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Before `start()` on every launch where consent is known (state is runtime configuration).

---

## Call Chain
```
AppsFlyer.setConsentData(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setConsentData]
  → AppsFlyerSDK.call('setConsentData', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setConsentData'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setConsentData') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setConsentData` (JsonRpcRequestParser.parseSetConsentDataRequest)
    → iOS: RNTransport.call('setConsentData') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setConsentData` (AFRPCSetConsentDataRequest)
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
| **Input** | `SetConsentDataParams { isUserSubjectToGDPR: boolean; hasConsentForDataUsage?; hasConsentForAdsPersonalization?; hasConsentForAdStorage? }` (booleans or null). Replaces the 6.x `AppsFlyerConsent` class (F-075). |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `setConsentData`: `__tests__/compatibility.test.js`, `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- Mutually exclusive in practice with TCF auto-collection (F-021); the plugin does not enforce that.

---

## Dependencies
```mermaid
flowchart LR
    F020["F-020 · Manual GDPR/DMA Consent"]:::privacyAndConsent
    classDef privacyAndConsent fill:#1098AD,color:#fff
```
