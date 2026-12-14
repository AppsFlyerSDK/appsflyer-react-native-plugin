---
id: F-003
name: Session-Ready Listener
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
SDK 7 uses a manual-start model: the native SDK signals when the app is in a state where a session can be launched, and the app calls `start()` from that signal. `registerSessionReadyListener(onReady)` is the RN surface for that signal and `isSessionReady()` is a one-off query of the current state. Without it apps cannot know when to call `start()` and either launch too early (failing) or never launch.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Registered synchronously right after `init()` (not in `init().then()`), per `.claude/rules/bridge-patterns.md` — delaying registration delays dispatch of the one callback that triggers `start()`. The native SDK emits `onSessionReady` once per foreground cycle (see `.claude/rules/known-issues-kb.md` "Android session-ready can stall if `init()` runs before the host Activity's first `onResume`").

---

## Call Chain
```
AppsFlyer.registerSessionReadyListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.registerSessionReadyListener]
  → AppsFlyerSDK.call('registerSessionReadyListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['registerSessionReadyListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('registerSessionReadyListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `registerSessionReadyListener` (no-param dispatch entry)
    → iOS: RNTransport.call('registerSessionReadyListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `registerSessionReadyListener` (AFRPCRegisterSessionReadyListenerRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.unregisterSessionReadyListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.unregisterSessionReadyListener]
  → AppsFlyerSDK.call('unregisterSessionReadyListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['unregisterSessionReadyListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('unregisterSessionReadyListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `unregisterSessionReadyListener` (no-param dispatch entry)
    → iOS: RNTransport.call('unregisterSessionReadyListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `unregisterSessionReadyListener` (AFRPCUnregisterSessionReadyListenerRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.isSessionReady(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.isSessionReady]
  → AppsFlyerSDK.call('isSessionReady', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['isSessionReady'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('isSessionReady') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `isSessionReady` (no-param dispatch entry)
    → iOS: RNTransport.call('isSessionReady') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `isSessionReady` (AFRPCIsSessionReadyRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`
```

Event delivery: native `onSessionReady` → `RNAppsFlyer_rpcEvent` → `RNTransport.subscribe` → `ListenerRegistry.dispatch` → `onReady()` (the payload is discarded). On Android the register/unregister RPCs run on the FIFO `listenerExecutor`; `isSessionReady` runs on `rpcExecutor`.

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
| **Input** | `onReady: () => void` for registration; no params for `unregisterSessionReadyListener` / `isSessionReady`. |
| **Output** | Registration and unregistration resolve `void`. `isSessionReady()` resolves the native value as-is (a boolean in practice; falsy values are passed through unchanged, see `__tests__/index.test.js`). The callback fires asynchronously each time native emits `onSessionReady`. |

---

## Tests
- `registerSessionReadyListener`: `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`
- `unregisterSessionReadyListener`: `__tests__/rpc-wire-contract.test.js`
- `isSessionReady`: `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- There is no timeout or fallback if `onSessionReady` never fires; app code awaiting it can stall (documented in `.claude/rules/bridge-patterns.md`, Deterministic ordering).
- `unregisterSessionReadyListener` stops native emission but leaves the JS callback in `ListenerRegistry`; re-registering replaces it.
- Android can stall readiness if `init()` runs before the host Activity's first `onResume`; the module passes `currentActivity` to `AppsFlyerRpcHandler` to mitigate this.

---

## Dependencies
```mermaid
flowchart LR
    F003["F-003 · Session-Ready Listener"]:::sdkCore
    F003 -->|"readiness is signalled by the initialized native SDK"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
