---
id: F-NNN
name: Feature Name
type: [sdkCore | privacyAndConsent | eventsAndRevenue | purchaseValidation | deepLinking | oneLinkAndGrowth | platformIntegration]
platform: [android | ios | both]
status: active / planned / deprecated / removed
last_verified: YYYY-MM-DD
depends_on: []
---

Metadata rules:

- `active` means the current public JS/TS API, native module and native bridge support the feature. Use `removed` for a tombstone that documents a deleted API and its replacement (see `MIGRATION.md`). Use `planned` or `deprecated` only when implementation or release evidence supports it.
- `platform` is exactly `android`, `ios`, or `both`. For core RPC methods, derive it from `RPC_MAP` in `@appsflyer-sdk/js-core-plugin` (`dist/generated/rpc-map.js`): a `null` platform entry means the call rejects with `UNSUPPORTED_ON_PLATFORM` on that platform.
- `depends_on` lists only feature IDs required by the implemented capability or its full documented workflow. Do not add topical similarity, optional configuration, helper reuse, or inverse "is used by" links. F-002 (transport) is implicit for every core RPC feature. In dependency diagrams, `A --> B` means A depends on B.
- Update `last_verified` only after checking the current `index.ts`/js-core-plugin API, `src/rn-transport.ts`, `RNAppsFlyerModule.kt` / `RNAppsFlyerImpl.swift` (or the Purchase Connector modules), the RPC contract fixtures, and tests. A prose-only edit does not count as verification.

## Business Purpose
Why this feature exists, and what the user or product loses if it is removed.

> TODO: enrich from product specs (Notion) when a database URL is available.

---

## Trigger
When this feature runs. State verified ordering: before `init()`, after `init()`, before `start()`, inside the session-ready callback, once per process, and so on. If ordering differs by platform, list each platform separately.

---

## Call Chain
```
AppsFlyer.method(params)                         [index.ts → js-core-plugin AppsFlyerSDK.method]
  → resolveRpc → RNTransport.call(wire, params)  [src/rn-transport.ts]
    → Android: RNAppsFlyerModule.executeRpc → executor → AppsFlyerRpcHandler   [RNAppsFlyerModule.kt]
    → iOS: RNAppsFlyer.executeRpc → RNAppsFlyerImpl → AppsFlyerRPCBridge       [RNAppsFlyer.mm, RNAppsFlyerImpl.swift]
```

---

## Files
| File | Role |
|------|------|

---

## Input / Output
| | |
|--|--|
| **Input** | What comes in |
| **Output** | What goes out |

For a `Promise`, say whether resolution means the native handler acknowledged the call, a native callback completed, or an event was delivered. Keep these distinct: synchronous JS validation errors, `UNSUPPORTED_ON_PLATFORM` rejections, native `{code, message}` rejections, and event payloads.

---

## Tests
`__tests__/file.test.js` — what the tests cover.

Name missing native, lifecycle, packaging, or end-to-end coverage explicitly. The Jest suites mock `src/NativeAppsFlyer`, so they prove JS dispatch, not native SDK behavior.

---

## Known Limitations
- Limitation — why it exists and what the risk is

---

## Dependencies
```mermaid
flowchart LR
    FXXX["F-XXX · This Feature"]:::typeA -->|"relationship"| FYYY["F-YYY · Other Feature"]:::typeB
    classDef typeA fill:#4C6EF5,color:#fff
```

If `depends_on` is empty, show a standalone node.
