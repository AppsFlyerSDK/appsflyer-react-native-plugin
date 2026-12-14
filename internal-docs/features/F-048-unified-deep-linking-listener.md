---
id: F-048
name: Unified Deep Linking (UDL) Listener
type: deepLinking
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
One callback for both direct and deferred deep links, with a normalized `{status: FOUND|NOT_FOUND|ERROR, deepLink}` result, so apps route users from OneLink clicks to the right content.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Registered before or right after `init()` (bridge-patterns canonical order puts it first). Fires on each deep-link resolution.

---

## Call Chain
```
AppsFlyer.registerDeepLinkListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.registerDeepLinkListener]
  → AppsFlyerSDK.call('registerDeepLinkListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['registerDeepLinkListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('subscribeForDeepLink') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `subscribeForDeepLink` (no-param dispatch entry)
    → iOS: RNTransport.call('registerDeeplinkListener') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `registerDeeplinkListener` (AFRPCRegisterDeeplinkListenerRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.unregisterDeepLinkListener(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.unregisterDeepLinkListener]
  → AppsFlyerSDK.call('unregisterDeepLinkListener', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['unregisterDeepLinkListener'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('unsubscribeForDeepLink') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → listenerExecutor (FIFO) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `unsubscribeForDeepLink` (no-param dispatch entry)
    → iOS: RPC_MAP entry is null → resolveRpc throws AppsFlyerError('UNSUPPORTED_ON_PLATFORM') → Promise rejects; native is never called
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`
```

Wire names differ: Android `subscribeForDeepLink` / `unsubscribeForDeepLink`, iOS `registerDeeplinkListener` (lowercase *l*). Event path:
- Android: native event → `normalizeDeepLinkEvent` maps `FOUND`→`found`, `NOT_FOUND`→`notFound`, `ERROR`→`failure` and lower-cases `error` (`RNAppsFlyerModule.kt`) → `RNAppsFlyer_rpcEvent`.
- js-core-plugin listens on both `onDeepLinkReceived` and `onDeepLinking`, then `normalizeDeepLinkData`: `normalizeDeepLinkStatus` maps any of these to `FOUND`/`NOT_FOUND`/`ERROR` (unknown → `NOT_FOUND`); `normalizeDeepLinkPayload` tries `JSON.parse` on a string `deepLink`, falling back to a parser for Android's legacy `Map.toString()` format.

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
| `android/src/test/java/com/appsflyer/reactnative/NormalizeDeepLinkEventTest.kt` | Android status normalization unit test |

---

## Input / Output
| | |
|--|--|
| **Input** | `DeepLinkCallbacks { onDeepLinking?(result) }`. |
| **Output** | `Promise<void>`; the callback receives `{status, deepLink, error?, …}`. |

---

## Tests
- `registerDeepLinkListener`: `__tests__/compatibility.test.js`, `__tests__/index.test.js`, `__tests__/rpc-contract.test.js`, `__tests__/rpc-wire-contract.test.js`
- `unregisterDeepLinkListener`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

`android/src/test/java/com/appsflyer/reactnative/NormalizeDeepLinkEventTest.kt` covers the Android-side status mapping.

---

## Known Limitations
- `unregisterDeepLinkListener` is unsupported on iOS (rejects with `UNSUPPORTED_ON_PLATFORM`), and does not remove the JS callback on Android.
- Status is normalized twice (Android native to lowercase, then js-core back to upper-case); changing either side alone breaks the contract.
- `.claude/rules/known-issues-kb.md` says js-core's deepLink parse always returns `{}`. That is stale: 7.1.0 tries `JSON.parse` first.
- `CLAUDE.md` calls listener registration init-order independent, while `known-issues-kb.md` records an Android case that needs `registerDeepLinkListener` before `init`. The two documents disagree.

---

## Dependencies
```mermaid
flowchart LR
    F048["F-048 · Unified Deep Linking UDL Listener"]:::deepLinking
    F048 -->|"dispatches once init resolves"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef deepLinking fill:#E64980,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
