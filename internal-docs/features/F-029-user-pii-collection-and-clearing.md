---
id: F-029
name: User PII Collection and Clearing
type: privacyAndConsent
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Sends hashed user PII (email, phone, names, Facebook login ID) for advanced matching, and clears it on logout or consent withdrawal.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
When the user logs in or updates profile data; `clearUserPii()` on logout.

---

## Call Chain
```
AppsFlyer.setUserEmail(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUserEmail]
  → AppsFlyerSDK.call('setUserEmail', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUserEmail'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setUserEmail') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setUserEmail` (JsonRpcRequestParser.parseSetUserEmailRequest)
    → iOS: RNTransport.call('setUserEmail') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUserEmail` (AFRPCSetUserEmailRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setUserPhone(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUserPhone]
  → AppsFlyerSDK.call('setUserPhone', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUserPhone'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setUserPhone') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setUserPhone` (JsonRpcRequestParser.parseSetUserPhoneRequest)
    → iOS: RNTransport.call('setUserPhone') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUserPhone` (AFRPCSetUserPhoneRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setUserFirstName(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUserFirstName]
  → AppsFlyerSDK.call('setUserFirstName', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUserFirstName'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setUserFirstName') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setUserFirstName` (JsonRpcRequestParser.parseSetUserFirstNameRequest)
    → iOS: RNTransport.call('setUserFirstName') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUserFirstName` (AFRPCSetUserFirstNameRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setUserLastName(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUserLastName]
  → AppsFlyerSDK.call('setUserLastName', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUserLastName'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setUserLastName') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setUserLastName` (JsonRpcRequestParser.parseSetUserLastNameRequest)
    → iOS: RNTransport.call('setUserLastName') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUserLastName` (AFRPCSetUserLastNameRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.setUserFbLoginId(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.setUserFbLoginId]
  → AppsFlyerSDK.call('setUserFbLoginId', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['setUserFbLoginId'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('setUserFbLoginId') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `setUserFbLoginId` (JsonRpcRequestParser.parseSetUserFbLoginIdRequest)
    → iOS: RNTransport.call('setUserFbLoginId') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `setUserFbLoginId` (AFRPCSetUserFbLoginIdRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.clearUserPii(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.clearUserPii]
  → AppsFlyerSDK.call('clearUserPii', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['clearUserPii'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('clearUserPii') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `clearUserPii` (no-param dispatch entry)
    → iOS: RNTransport.call('clearUserPii') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `clearUserPii` (AFRPCClearUserPiiRequest)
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
| **Input** | `setUserEmail({email})`, `setUserPhone({countryCode, phoneNumber})`, `setUserFirstName({firstName})`, `setUserLastName({lastName})`, `setUserFbLoginId({fbLoginId})`, `clearUserPii()`. |
| **Output** | `Promise<void>`: resolves with `undefined` once the native RPC handler acknowledges the call. A native-side failure resolves `executeRpc` with `{success:false, error}`, which `RNTransport.call` turns into a rejection with a plain `{code, message}` object (not an `AppsFlyerError` instance). |

---

## Tests
- `setUserEmail`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `setUserPhone`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `setUserFirstName`: `__tests__/rpc-wire-contract.test.js`
- `setUserLastName`: `__tests__/rpc-wire-contract.test.js`
- `setUserFbLoginId`: `__tests__/rpc-wire-contract.test.js`
- `clearUserPii`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- `fbLoginId` IDs run 15-18 digits, beyond JS's safe-integer range — pass a string (`MIGRATION.md`; precision test in `__tests__/rpc-wire-contract.test.js`).
- Multi-email with crypt type (`setUserEmails`) was removed in 7.0.0 (F-074).

---

## Dependencies
```mermaid
flowchart LR
    F029["F-029 · User PII Collection and Clearing"]:::privacyAndConsent
    classDef privacyAndConsent fill:#1098AD,color:#fff
```
