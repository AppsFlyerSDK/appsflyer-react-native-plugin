---
id: F-054
name: Deep-Link URL Parameter Appending
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Appends parameters to App Links / Universal Links whose URL contains a given substring, so non-OneLink links can still be attributed.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Before `start()`.

---

## Call Chain
```
AppsFlyer.appendParametersToDeepLinkingURL(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.appendParametersToDeepLinkingURL]
  → AppsFlyerSDK.call('appendParametersToDeepLinkingURL', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['appendParametersToDeepLinkingURL'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('appendParametersToDeepLinkingURL') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `appendParametersToDeepLinkingURL` (JsonRpcRequestParser.parseAppendParametersToDeepLinkingURLRequest)
    → iOS: RNTransport.call('appendParametersToDeepLinkingURL') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `appendParametersToDeepLinkingURL` (AFRPCAppendParametersToDeepLinkingURLRequest)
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
| **Input** | `{ contains: string; parameters: Record<string, string> }`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `appendParametersToDeepLinkingURL`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- None identified beyond the platform scope above.

---

## Dependencies
```mermaid
flowchart LR
    F054["F-054 · Deep-Link URL Parameter Appending"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
