---
id: F-072
name: "Removed: setCollectIMEI"
type: privacyAndConsent
platform: android
status: removed
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Removed in 7.0.0 (SDK 7 / js-core-plugin migration). IMEI collection is no longer an opt-out toggle. Kept as a tombstone so old references and support tickets can be traced. Replacement: F-023 `setImeiData` (manual value).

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
    F072["F-072 · Removed: setCollectIMEI"]:::privacyAndConsent
    classDef privacyAndConsent fill:#1098AD,color:#fff
```
