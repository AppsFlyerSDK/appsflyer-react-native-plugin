---
id: F-005
name: New Architecture Runtime Guard
type: sdkCore
platform: both
status: active
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Since 7.0.0 the plugin has no legacy-bridge fallback. `index.ts` throws a descriptive error at import time when React Native's New Architecture is not active, instead of letting the app hit an obscure native crash when `TurboModuleRegistry.getEnforcing('RNAppsFlyer')` fails. The error tells developers exactly how to enable the New Architecture or to stay on `react-native-appsflyer@^6`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Module evaluation of `index.ts` (first `import ... from 'react-native-appsflyer'`), skipped when the global `jest` is defined.

---

## Call Chain
```
import 'react-native-appsflyer'                              [index.ts]
  → typeof jest === "undefined" ?
    → isNewArchitectureEnabled = globalThis.RN$Bridgeless === true || globalThis.__turboModuleProxy != null
      → false → throw new Error("react-native-appsflyer 7.0.0+ requires React Native's New Architecture …")
```

---

## Files
| File | Role |
|------|------|
| `index.ts` | Import-time guard at the top of the module |
| `package.json` | `peerDependencies.react-native >= 0.76.0` |

---

## Input / Output
| | |
|--|--|
| **Input** | Runtime globals `RN$Bridgeless` and `__turboModuleProxy`. |
| **Output** | No-op when the New Architecture is active; otherwise a synchronous `Error` thrown during import. |

---

## Tests
No test exercises the guard: Jest defines `jest`, so the branch is skipped in every suite.

---

## Known Limitations
- Detection relies on React Native internals (`RN$Bridgeless`, `__turboModuleProxy`) that may change between RN releases.
- The guard is skipped whenever a global `jest` exists, so it is untested by design.

---

## Dependencies
```mermaid
flowchart LR
    F005["F-005 · New Architecture Runtime Guard"]:::sdkCore
    classDef sdkCore fill:#4C6EF5,color:#fff
```
