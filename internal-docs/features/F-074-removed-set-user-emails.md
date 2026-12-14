---
id: F-074
name: "Removed: setUserEmails (multi-email with crypt type)"
type: privacyAndConsent
platform: both
status: removed
last_verified: 2026-12-14
depends_on: []
---

## Business Purpose
Removed in 7.0.0 (SDK 7 / js-core-plugin migration). Multi-email hashing with a crypt-type argument was removed. Kept as a tombstone so old references and support tickets can be traced. Replacement: F-029 `setUserEmail` (single email).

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
    F074["F-074 · Removed: setUserEmails multi-email with crypt type"]:::privacyAndConsent
    classDef privacyAndConsent fill:#1098AD,color:#fff
```
