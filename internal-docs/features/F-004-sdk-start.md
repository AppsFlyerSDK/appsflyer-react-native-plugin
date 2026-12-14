---
id: F-004
name: SDK Start (session launch)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001", "F-003"]
---

## Business Purpose
`AppsFlyer.start()` sends the launch (session) request that drives install/re-engagement attribution, conversion data and deferred deep linking. In SDK 7 nothing is sent until the app calls it, so without `start()` the plugin measures nothing.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Called from inside the `registerSessionReadyListener` callback (F-003), once per session-ready event. `.claude/rules/bridge-patterns.md` shows wrapping it in a Promise when app code must run strictly after the launch.

---

## Call Chain
```
AppsFlyer.start(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.start]
  → AppsFlyerSDK.call('start', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['start'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('start') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `start` (JsonRpcRequestParser.parseStartRequest)
    → iOS: RNTransport.call('start') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `start` (AFRPCStartRequest)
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
| **Input** | `StartParams { awaitResponse?: boolean }` (default `{}`); `awaitResponse` is forwarded unchanged on both platforms. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). With `awaitResponse: true` the native layer waits for the launch response (native timeout iOS 10s / Android 5s per `__tests__/threading.test.js`); a timeout settles as a rejection, not a hang. |

---

## Tests
- `start`: `__tests__/expo-app-delegate.test.js`, `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`, `__tests__/threading.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- Calling `start()` before `init()` fails natively (SDK-level failure → rejection), covered in `__tests__/rpc-contract.test.js`.
- On Android, `start` runs on the 4-thread `rpcExecutor`, so it is not ordered relative to concurrently issued non-listener RPCs (e.g. setters issued just before it). Setters that must reach the first launch should be awaited before `start()`.

---

## Dependencies
```mermaid
flowchart LR
    F004["F-004 · SDK Start session launch"]:::sdkCore
    F004 -->|"requires initialized SDK"| F001["F-001 · SDK Initialization"]:::sdkCore
    F004 -->|"is called from the session-ready callback"| F003["F-003 · Session-Ready Listener"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
