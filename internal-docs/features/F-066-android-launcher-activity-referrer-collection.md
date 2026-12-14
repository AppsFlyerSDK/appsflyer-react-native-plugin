---
id: F-066
name: Android Launcher-Activity Data Collection
type: platformIntegration
platform: android
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Lets the Android SDK collect intent data from the launcher Activity, for apps where the JS layer starts after that Activity has already been created.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
App-defined; usually right after `init()`.

---

## Call Chain
```
AppsFlyer.collectDataFromLauncherActivity(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.collectDataFromLauncherActivity]
  → AppsFlyerSDK.call('collectDataFromLauncherActivity', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['collectDataFromLauncherActivity'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('collectDataFromLauncherActivity') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `collectDataFromLauncherActivity` (NOT in the committed Android contract fixture's dispatch table)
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
| **Input** | None. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `collectDataFromLauncherActivity`: **no test references this method**

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- The other platform has a `null` RPC_MAP entry, so the call rejects with `AppsFlyerError('UNSUPPORTED_ON_PLATFORM')` instead of being a silent no-op — callers on shared code paths must guard with `Platform.OS` or `.catch()`.
- `collectDataFromLauncherActivity` is the only Android wire method missing from the committed Android contract fixture's dispatch table (`__tests__/fixtures/android-rpc-contract.json`), and no test references it. It may reject with 404 `METHOD_NOT_FOUND` on the current bridge (7.0.13). Not verified at runtime.
- Missing from `MIGRATION.md`.

---

## Dependencies
```mermaid
flowchart LR
    F066["F-066 · Android Launcher-Activity Data Collection"]:::platformIntegration
    F066 -->|"requires initialized SDK"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef platformIntegration fill:#D9480F,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
