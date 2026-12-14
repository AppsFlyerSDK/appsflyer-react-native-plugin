---
id: F-037
name: In-App Purchase Validation (v2)
type: purchaseValidation
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Validates a store purchase with AppsFlyer's servers and logs the revenue event only if the purchase is genuine, protecting revenue reporting from fraud. `AFPurchaseType` (`subscription`, `oneTimePurchase`) names the purchase kind.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
After the app's own billing flow completes a purchase. Independent of the Purchase Connector (F-039…F-046), which observes transactions automatically.

---

## Call Chain
```
AppsFlyer.validateAndLogInAppPurchase(…)                                   [index.ts → @appsflyer-sdk/js-core-plugin@7.1.0 dist/appsflyer-sdk.js: AppsFlyerSDK.validateAndLogInAppPurchase]
  → AppsFlyerSDK.call('validateAndLogInAppPurchase', params) → resolveRpc(…, transport.platform)   [dist/rpc-resolver.js; RPC_MAP['validateAndLogInAppPurchase'] in dist/generated/rpc-map.js]
    → Android: RNTransport.call('validateAndLogInAppPurchase'; params `purchase.purchaseType` → `purchaseType` via `androidPurchaseType`, `purchase.purchaseToken` → `purchaseToken`, `purchase.productId` → `productId`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyerModule.executeRpc → rpcExecutor (pool of 4) → AppsFlyerRpcHandler.execute   [android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerModule.kt]
        → af-android-plugin-bridge 7.0.13 wire `validateAndLogInAppPurchase` (JsonRpcRequestParser.parseValidateAndLogInAppPurchaseRequest)
    → iOS: RNTransport.call('validateAndLogInAppPurchase'; params `purchase.productId` → `product.productId`, `purchase.transactionId` → `transaction.transactionId`, `purchase.purchaseType` → `transaction.purchaseType` via `iosPurchaseType`) → NativeAppsFlyer.executeRpc(json)   [src/rn-transport.ts, src/NativeAppsFlyer.ts]
      → RNAppsFlyer.executeRpc → RNAppsFlyerImpl.executeRpc → @MainActor AppsFlyerRPCBridge.shared.executeJson   [ios/RNAppsFlyer.mm, ios/RNAppsFlyerImpl.swift]
        → AppsFlyerRPC 7.0.13 wire `validateAndLogInAppPurchase` (AFRPCValidateAndLogInAppPurchaseV2Request)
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
| `index.ts` | `AFPurchaseType` constants |

---

## Input / Output
| | |
|--|--|
| **Input** | `ValidateAndLogInAppPurchaseParams { purchase; additionalParameters? }`. `purchase` is typed `unknown` by js-core-plugin: Android expects `{purchaseType, productId, purchaseToken}`, iOS `{purchaseType, productId, transactionId}`. |
| **Output** | `Promise<Record<string, unknown>>` — the native validation result object; native failures reject with `{code, message}`. |

---

## Tests
- `validateAndLogInAppPurchase`: `__tests__/compatibility.test.js`, `__tests__/index.test.js`, `__tests__/rpc-wire-contract.test.js`

All Jest suites mock `src/NativeAppsFlyer` (`__tests__/setup.js`), so they prove the JS dispatch — wire method name and params, checked against native-derived fixtures in `__tests__/rpc-wire-contract.test.js` — not native SDK behavior. No native unit tests cover this feature; Android has only `IsListenerLifecycleCallTest.kt` and `NormalizeDeepLinkEventTest.kt`, and iOS has none in this repo. End-to-end coverage depends on the `ios-e2e.yml` / `android-e2e.yml` scenario runs.

---

## Known Limitations
- `purchase` is not narrowed per platform in TypeScript; a wrong shape is only caught natively.
- iOS sandbox receipts need `setUseReceiptValidationSandbox` (F-038).

---

## Dependencies
```mermaid
flowchart LR
    F037["F-037 · In-App Purchase Validation v2"]:::purchaseValidation
    F037 -->|"requires initialized SDK"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef purchaseValidation fill:#F59F00,color:#fff
    classDef sdkCore fill:#4C6EF5,color:#fff
```
