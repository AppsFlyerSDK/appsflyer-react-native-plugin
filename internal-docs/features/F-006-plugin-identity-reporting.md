---
id: F-006
name: Plugin Identity Reporting (setPluginInfo)
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: ["F-001"]
---

## Business Purpose
Tells the native SDK which wrapper is calling it (`react_native` or `expo`) and which plugin version, so AppsFlyer can attribute traffic and support issues to the right integration. There is no public API for it; it rides along with `init()`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Every `AppsFlyer.init()` call, fired before the `init` RPC and not awaited.

---

## Call Chain
```
AppsFlyer.init(params)                                             [index.ts → js-core-plugin AppsFlyerSDK.init]
  → this.call('setPluginInfo', {plugin, pluginVersion}).catch(() => {})   (fire-and-forget)
    → resolveRpc → RNTransport.call('setPluginInfo', …) → NativeAppsFlyer.executeRpc
      → Android: RNAppsFlyerModule → rpcExecutor → AppsFlyerRpcHandler (JsonRpcRequestParser.parseSetPluginInfoRequest)
      → iOS: RNAppsFlyerImpl → AppsFlyerRPCBridge (AFRPCSetPluginInfoRequest; also maps additionalParams, never sent by RN)
  → await this.call('init', params)

Identity values:
PLUGIN_NAME = NativeModules.ExponentConstants != null ? "expo" : "react_native"   [index.ts]
pluginVersion = require("./package.json").version                                   [index.ts]
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | `PLUGIN_NAME` detection and `new AppsFlyerSDK(new RNTransport(), {plugin, pluginVersion})` |
| `node_modules/@appsflyer-sdk/js-core-plugin/dist/appsflyer-sdk.js` | `AppsFlyerSDK.init` sends `setPluginInfo` best-effort |
| `package.json` | `version` — the reported plugin version |
| `android/src/main/java/com/appsflyer/reactnative/RNAppsFlyerConstants.kt` | `PLUGIN_VERSION` — not sent to the SDK; only used as a Purchase Connector log tag |
| `ios/RNAppsFlyer.h` | `kAppsFlyerPluginVersion` — marked dead code in a TODO; not sent |

---

## Input / Output
| | |
|--|--|
| **Input** | Internal: `{plugin: 'react_native' | 'expo', pluginVersion: package.json version}`. |
| **Output** | None visible to the app; failures are swallowed by `.catch(() => {})`. |

---

## Tests
`__tests__/index.test.js` asserts `init()` sends `setPluginInfo` then `init` on Android and the iOS wire method; `__tests__/version-sync.test.js` keeps the native version literals aligned with `package.json`.

---

## Known Limitations
- Success of `init()` does not prove plugin identity was reported — failures are silent.
- On Android `setPluginInfo` runs on `rpcExecutor` while `init` runs on `listenerExecutor`, so native may receive it before or after `init`.
- The two native version literals are not what is reported; they are kept in sync only for the release checklist (`.claude/rules/release-versioning.md` §1).

---

## Dependencies
```mermaid
flowchart LR
    F006["F-006 · Plugin Identity Reporting setPluginInfo"]:::sdkCore
    F006 -->|"is sent from inside init"| F001["F-001 · SDK Initialization"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
