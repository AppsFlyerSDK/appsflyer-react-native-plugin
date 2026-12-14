---
id: F-056
name: Push-Notification Attribution Data
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Reports push-notification opens for retargeting attribution: iOS forwards the push payload, Android sends campaign data explicitly.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
When the app opens from a push notification.

---

## Call Chain
```
AppsFlyer.handlePushNotification(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.handlePushNotification]
  → AppsFlyerSDK.call('handlePushNotification', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['handlePushNotification'] in dist/generated/rpc-map.js]
    → Android: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
    → iOS: RNTransport.call('handlePushNotification') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `handlePushNotification` (AFRPCHandlePushNotificationRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.sendPushNotificationData(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.sendPushNotificationData]
  → AppsFlyerSDK.call('sendPushNotificationData', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['sendPushNotificationData'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('sendPushNotificationData') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `sendPushNotificationData` (JsonRpcRequestParser.parseSendPushNotificationDataRequest)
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
| **Input** | iOS `handlePushNotification({pushPayload})`; Android `sendPushNotificationData({campaign, pid, isRetargeting?, additionalParameters?})`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `handlePushNotification`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `sendPushNotificationData`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- Each method is supported on one platform only; calling it on the other rejects with `UNSUPPORTED_ON_PLATFORM`, so shared code must branch on `Platform.OS`.

---

## Dependencies
```mermaid
flowchart LR
    F056["F-056 · Push-Notification Attribution Data"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
