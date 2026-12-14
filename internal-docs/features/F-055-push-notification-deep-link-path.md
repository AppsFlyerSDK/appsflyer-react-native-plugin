---
id: F-055
name: Push-Notification Deep-Link Path Configuration
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-048"]
---

## Business Purpose
Tells the SDK where in a push payload the OneLink lives (a key path), so push-opened deep links resolve through UDL.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Before `start()`.

---

## Call Chain
```
AppsFlyer.addPushNotificationDeepLinkPath(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.addPushNotificationDeepLinkPath]
  → AppsFlyerSDK.call('addPushNotificationDeepLinkPath', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['addPushNotificationDeepLinkPath'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('addPushNotificationDeepLinkPath') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `addPushNotificationDeepLinkPath` (JsonRpcRequestParser.parseAddPushNotificationDeepLinkPathRequest)
    → iOS: RNTransport.call('addPushNotificationDeepLinkPath') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `addPushNotificationDeepLinkPath` (AFRPCAddPushNotificationDeepLinkPathRequest)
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
| `Docs/RN_PushNotification.md` | Public guide |

---

## Input / Output
| | |
|--|--|
| **Input** | `{ deepLinkPath: string[] }`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `addPushNotificationDeepLinkPath`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- None identified beyond the platform scope above.

---

## Dependencies
```mermaid
flowchart LR
    F055["F-055 · Push-Notification Deep-Link Path Configuration"]:::deepLinking
    F055 -->|"resolved push links arrive via UDL"| F048["F-048 · Unified Deep Linking UDL Listener"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
