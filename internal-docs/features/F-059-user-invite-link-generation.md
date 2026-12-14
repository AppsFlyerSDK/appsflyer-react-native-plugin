---
id: F-059
name: User-Invite Link Generation
type: oneLinkAndGrowth
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-058"]
---

## Business Purpose
Generates shareable OneLink invite URLs carrying referral parameters, and logs the invite event, so referral campaigns can be attributed.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
When the user taps 'invite a friend'.

---

## Call Chain
```
AppsFlyer.generateInviteLink(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.generateInviteLink]
  → AppsFlyerSDK.call('generateInviteLink', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['generateInviteLink'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('generateInviteLink'; params `parameters.channel` → `channel`, `parameters.campaign` → `campaign`, `parameters.referrerName` → `referrerName`, `parameters.referrerImageUrl` → `referrerImageUrl`, `parameters.referrerCustomerId` → `customerId`, `parameters.baseDeepLink` → `baseDeepLink`, `parameters.brandDomain` → `brandDomain`, `parameters.userParams` → `userParams`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `generateInviteLink` (JsonRpcRequestParser.parseGenerateInviteLinkRequest)
    → iOS: RNTransport.call('generateInviteLink'; params `parameters.channel` → `channel`, `parameters.campaign` → `campaign`, `parameters.referrerName` → `referrerName`, `parameters.referrerImageUrl` → `referrerImageUrl`, `parameters.referrerCustomerId` → `referrerCustomerId`, `parameters.baseDeepLink` → `baseDeepLink`, `parameters.brandDomain` → `brandDomain`, `parameters.userParams` → `userParams`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `generateInviteLink` (AFRPCGenerateInviteLinkRequest)
  ← native { success, data | error } (RNAppsFlyerModule.normalize / RNAppsFlyerImpl.normalize) → RNTransport.call resolves `data` or rejects `error`

AppsFlyer.logInvite(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.logInvite]
  → AppsFlyerSDK.call('logInvite', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['logInvite'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('logInvite') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `logInvite` (JsonRpcRequestParser.parseLogInviteRequest)
    → iOS: RNTransport.call('logInvite') → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `logInvite` (AFRPCLogInviteRequest)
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
| **Input** | `generateInviteLink({parameters?, awaitResponse?})`; `logInvite({channel, eventParameters?})`. |
| **Output** | `generateInviteLink` resolves the invite URL string (6.x used success/error callbacks); `logInvite` resolves `void`. |

---

## Tests
- `generateInviteLink`: `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`
- `logInvite`: `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- Fails natively if no OneLink ID was configured (F-058).

---

## Dependencies
```mermaid
flowchart LR
    F059["F-059 · User-Invite Link Generation"]:::oneLinkAndGrowth
    F059 -->|"uses the configured OneLink template"| F058["F-058 · App-Invite OneLink ID Configuration"]:::oneLinkAndGrowth
    classDef oneLinkAndGrowth fill:#7048E8,color:#fff
```
