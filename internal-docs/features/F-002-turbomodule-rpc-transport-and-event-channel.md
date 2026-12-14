---
id: F-002
name: TurboModule RPC Transport & Event Channel
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Every core capability in this plugin crosses the JS/native boundary through one TurboModule method, `executeRpc(requestJson)`, and one event name, `RNAppsFlyer_rpcEvent`. This repo owns only that glue: `RNTransport` adapts it to `@appsflyer-sdk/js-core-plugin`'s `RpcTransport` interface, and the two native modules forward JSON to the AppsFlyer RPC bridges and normalize responses into one `{success, data|error}` envelope. Removing or breaking it breaks every core API at once; keeping it framework-thin is what lets the same js-core-plugin serve React Native, Capacitor and Cordova.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Request path: on every `AppsFlyer.*` core call. Event path: the first `register*Listener` call invokes `AppsFlyerSDK.ensureEventsSubscribed()`, which calls `RNTransport.subscribe` once per SDK instance; native then pushes events whenever the native SDK emits them. The TurboModule is created lazily by `TurboModuleRegistry.getEnforcing('RNAppsFlyer')` when `index.ts` is first imported.

---

## Call Chain
```
Request / response:
AppsFlyerSDK.call(method, params) → resolveRpc(method, params, RNTransport.platform)   [js-core-plugin dist/appsflyer-sdk.js, dist/rpc-resolver.js]
  → RNTransport.call(wireMethod, wireParams)                                            [src/rn-transport.ts]
    → JSON.stringify({method, params}) → NativeAppsFlyer.executeRpc(requestJson)        [src/NativeAppsFlyer.ts — TurboModuleRegistry.getEnforcing('RNAppsFlyer')]
      → Android: RNAppsFlyerModule.executeRpc                                          [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → isListenerLifecycleCall(requestJson) ? listenerExecutor : rpcExecutor
          → safeDispatchToNative → AppsFlyerRpcHandler.execute(requestJson) → normalize(RpcResponse)
          → exceptions → normalizeError(500, message); promise.resolve(normalizedJson)
      → iOS: RNAppsFlyer.executeRpc (ObjC++ adapter, RCT_EXPORT_MODULE(RNAppsFlyer))     [ios/RNAppsFlyer.mm]
        → RNAppsFlyerImpl.executeRpc → Task { @MainActor } AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyerImpl.swift]
          → normalize(iosResponseJson) unwraps AFRPCResponse {result:{success,data}} → {success,data} or {success:false,error}
          → if method == "initialize" && succeeded → AppsFlyerAttribution.shared.bridgeReady = true
    ← JSON.parse(responseJson): success → return data; failure → Promise.reject(error {code, message})

Events:
Android: AppsFlyerRpcHandler(pluginNotifier) → RCTDeviceEventEmitter.emit("RNAppsFlyer_rpcEvent", normalizeDeepLinkEvent(json))   [RNAppsFlyerModule.kt]
iOS:     AppsFlyerRPCBridge.shared.setEventHandler → eventEmitter → sendEventWithName("RNAppsFlyer_rpcEvent", json)   [RNAppsFlyerImpl.init, RNAppsFlyer.mm init]
  → NativeEventEmitter(NativeAppsFlyer).addListener("RNAppsFlyer_rpcEvent")              [src/rn-transport.ts: RNTransport.subscribe]
    → JSON.parse if string (malformed → console.error, dropped) → listener(envelope)
      → ListenerRegistry.dispatch(event) → callback registered for event.event           [js-core-plugin dist/listener-registry.js]
```

---

## Files
| File | Role |
|------|------|
| `src/NativeAppsFlyer.ts` | Codegen spec: `executeRpc(requestJson): Promise<string>`, `addListener`, `removeListeners` |
| `src/rn-transport.ts` | `RNTransport` (`platform`, `call`, `subscribe`) — the only framework glue this repo owns |
| `index.ts` | Constructs the single `AppsFlyerSDK` with `new RNTransport()` |
| `android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt` | TurboModule; `LISTENER_LIFECYCLE_METHODS`, two executors, `normalize`/`normalizeError`, `normalizeDeepLinkEvent`, `invalidate()` shuts both pools down |
| `android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerPackage.kt` | `BaseReactPackage` registering `RNAppsFlyer` as a TurboModule |
| `react-native.config.js` | Autolinking: registers `RNAppsFlyerPackage` and `PCAppsFlyerPackage` on Android |
| `ios/RNAppsFlyer.h / ios/RNAppsFlyer.mm` | ObjC++ `RCTEventEmitter <RCTTurboModule>` adapter; `supportedEvents = [RNAppsFlyer_rpcEvent]`; `getTurboModule` returns `NativeAppsFlyerSpecJSI` |
| `ios/RNAppsFlyerImpl.swift` | Swift dispatch, `@MainActor` hops, iOS response normalization |
| `react-native-appsflyer.podspec` | `AppsFlyerRPC` 7.0.13 pod dependency, Swift-header script phase, `install_modules_dependencies` |
| `android/build.gradle` | `af-android-sdk-bom` 7.0.1 + `af-android-plugin-bridge` 7.0.13 dependencies |
| `package.json` | `codegenConfig` (`RNAppsFlyerSpec`, `jsSrcsDir: src`) |

---

## Input / Output
| | |
|--|--|
| **Input** | Any `{method, params}` produced by `resolveRpc`; native events are JSON envelopes `{event, data, timestamp?, origin?}`. |
| **Output** | Resolved `data` (any JSON value) or a rejection with `{code, message}`. Native-side failures never reject the TurboModule promise itself; only a call that never reaches native does. |

---

## Tests
- `__tests__/rn-transport.test.js` — malformed event envelopes are dropped and delivery stops after `remove()`.
- `__tests__/rpc-contract.test.js` — normalized success/error shapes, transport-only rejection, event pass-through fidelity (no dedup), iOS 422→404 remap intentionally dropped.
- `__tests__/rpc-wire-contract.test.js` — every dispatched request checked against params native actually reads (`__tests__/fixtures/*-rpc-contract.json`, generated by `scripts/generate-*-rpc-contract.js`).
- `__tests__/threading.test.js` — a native timeout settles as `{success:false}`; a never-resolving `executeRpc` is a real hang.
- `android/src/test/java/com/appsflyer/reactnative/IsListenerLifecycleCallTest.kt`, `NormalizeDeepLinkEventTest.kt` — executor routing and Android deep-link status normalization.
- No iOS native test for `RNAppsFlyerImpl.normalize` exists in this repo.

---

## Known Limitations
- No timeout exists in the transport: if native never resolves the promise the JS call hangs forever (`__tests__/threading.test.js` documents this).
- Error codes are not aligned across platforms — Android uses distinct numeric codes (e.g. 404 `METHOD_NOT_FOUND`), iOS codes are not cross-checked against that numbering (`.claude/rules/bridge-patterns.md`), so do not branch on `error.code` across platforms.
- `ListenerRegistry.on` stores one callback per event name (a `Map.set`), so a second `register*Listener` call replaces the previous JS callback instead of adding one.
- `RNTransport.subscribe` is called once per `AppsFlyerSDK` instance and never removed; `unregister*` RPCs stop native delivery but do not clear the JS callback.
- Android's `pluginNotifier` emits through `reactApplicationContext` without checking `hasActiveReactInstance()`, unlike the Purchase Connector module.

---

## Dependencies
```mermaid
flowchart LR
    F002["F-002 · TurboModule RPC Transport & Event Channel"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
