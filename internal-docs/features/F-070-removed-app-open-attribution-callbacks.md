---
id: F-070
name: "Removed: onAppOpenAttribution / onAttributionFailure"
type: deepLinking
platform: both
status: removed
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Removed in 7.0.0 (SDK 7 / js-core-plugin migration). The legacy direct deep-link callbacks were replaced by Unified Deep Linking. Kept as a tombstone so old references and support tickets can be traced. Replacement: F-048 `registerDeepLinkListener`.

> TODO: enrich from product specs — provide a Notion database URL and re-run Phase 4 of `.claude/prompts/generate-feature-catalog.md` to fill this automatically.

---

## Trigger
Not callable in 7.x.

---

## Call Chain
```
(removed — no code path in 7.x; see MIGRATION.md)
```

---

## Files
| File | Role |
|------|------|
| `MIGRATION.md` | 6.x → 7.0.0 migration table |

---

## Input / Output
| | |
|--|--|
| **Input** | n/a |
| **Output** | n/a |

---

## Tests
None (removed).

---

## Known Limitations
- Calling it from 7.x code fails at the TypeScript level, or with `undefined is not a function` at runtime.

---

## Dependencies
```mermaid
flowchart LR
    F070["F-070 · Removed: onAppOpenAttribution / onAttributionFailure"]:::deepLinking
    classDef deepLinking fill:#E64980,color:#fff
```
