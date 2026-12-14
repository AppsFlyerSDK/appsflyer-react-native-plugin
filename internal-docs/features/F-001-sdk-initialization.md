---
id: F-001
name: SDK Initialization
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
`AppsFlyer.init({devKey, appId})` configures the native AppsFlyer SDK 7 singleton with the app's dev key and, on iOS, the numeric Apple App ID. Every other SDK capability that reports to AppsFlyer (sessions, events, attribution) depends on this configuration — without it `start()` and `logEvent()` fail natively. Initialization does not start a session and does not register any listener; those are separate explicit calls in the SDK 7 manual-start model (see `MIGRATION.md` "`initSdk` → `init` + explicit startup").

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Called once during app startup, from JS, typically at module scope or in the root component. Canonical order documented in `.claude/rules/bridge-patterns.md`: `registerDeepLinkListener` → `init` → config setters → `registerConversionListener` → `registerSessionReadyListener(() => start())`, all registered synchronously (not inside `init(...).then()`). Nothing in JS prevents calling `init` twice.

---

## Call Chain
```
AppsFlyer.init(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.init]
  → AppsFlyerSDK.call('init', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['init'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('init') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `init` (JsonRpcRequestParser.parseInitRequest)
    → iOS: RNTransport.call('initialize') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `initialize` (AFRPCInitRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`
```

`AppsFlyerSDK.init` first fires `setPluginInfo` without awaiting it (see F-006), then awaits the `init` RPC. On Android `init` is a listener-lifecycle method and runs on the FIFO `listenerExecutor`; the `AppsFlyerRpcHandler` was constructed with `contextProvider = currentActivity ?: reactApplicationContext`. On iOS, a successful `initialize` response makes `RNAppsFlyerImpl.executeRpc` set `AppsFlyerAttribution.shared.bridgeReady = true`, which flushes any buffered URL / user-activity (F-049).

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
| `ios/AppsFlyerAttribution.swift` | `bridgeReady` flipped after a successful `initialize` |

---

## Input / Output
| | |
|--|--|
| **Input** | `InitParams { devKey: string; appId?: string | null }`. `appId` is mapped only on iOS (required there by `AFRPCInitRequest`); the Android mapping drops it. No JS-side validation. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). No session is sent and no listener is registered. |

---

## Tests
- `init`: `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- Android's `JsonRpcRequestParser.parseInitRequest` reads `devKey` with `optString` (default `""`) — the committed fixture notes every Android accessor is optional, so a missing key is not rejected at parse time; validation (if any) happens deeper in the native bridge.
- `setPluginInfo` is fire-and-forget and, on Android, runs on `rpcExecutor` while `init` runs on `listenerExecutor`, so their native ordering is not guaranteed (see F-006).
- The `appId` must be the numeric Apple ID on iOS; passing it on Android is harmless because the Android mapping drops it (`CLAUDE.md`, Critical constraints).

---

## Dependencies
```mermaid
flowchart LR
    F001["F-001 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
