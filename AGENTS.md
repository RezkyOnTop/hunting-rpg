# AGENTS.md — Hunting RPG Collaborative AI Rules

This repository is the single source of truth for a three-developer Roblox Hunting RPG project (`hunting-rpg`). Every human developer and AI assistant MUST follow these rules before proposing or writing code.

---

## 1. Mandatory Source-of-Truth Inspection

Before starting ANY task, read in order:
1. `AGENTS.md` (this file)
2. `README.md`
3. `GDD.md`
4. `docs/00_MASTER/MASTER_ARCHITECTURE.md`
5. `docs/00_MASTER/API_CONTRACTS.md`
6. `docs/00_MASTER/GLOBAL_RULES.md`
7. `docs/00_MASTER/DECISION_LOG.md`
8. `docs/00_MASTER/MODULE_STATUS.md`
9. `CHANGELOG.md`
10. Relevant module docs (`docs/01_CORE/`, `docs/02_COMBAT_MONSTERS/`, or `docs/03_INVENTORY_ECONOMY_UI/`)
11. Actual source files in `src/` (and the connected Roblox Studio place state if applicable)

Never invent undocumented decisions, assume unimplemented APIs exist, or claim unexecuted tests passed.

---

## 2. Team & Module Ownership

| Role | Primary Code Ownership | Primary Docs Ownership |
| --- | --- | --- |
| **Developer 1** (Technical Director & Core Engineer) | `ServerScriptService/Core/` (`src/server/Core/`), shared core interfaces & registries (`src/shared/Core/`) | `docs/00_MASTER/`, `docs/01_CORE/`, root governance docs |
| **Developer 2** (Combat, Monsters & Environments) | Combat, weapons, monster AI, monster lifecycle, hunting environments (`src/server/Combat/`, `src/server/Monsters/`, `src/server/World/`, combat client scripts) | `docs/02_COMBAT_MONSTERS/` |
| **Developer 3** (Inventory, Economy, Quests & UI) | Inventory, items, equipment, loot, quests, economy, UI systems (`src/server/Inventory/`, `src/server/Economy/`, `src/server/Quests/`, `src/client/UI/`) | `docs/03_INVENTORY_ECONOMY_UI/` |

### Strict Ownership Boundaries
- Do **not** directly modify another developer's module or public API without explicit agreement and an entry in `docs/00_MASTER/INTEGRATION_QUEUE.md`.
- Do **not** bypass `docs/00_MASTER/API_CONTRACTS.md` with direct cross-module table access, undocumented globals, or ad-hoc `RemoteEvent` / `RemoteFunction` instances.
- Developer 2 and Developer 3 **must never** directly read/write `DataStoreService` or mutate another module's authoritative state; all persistence goes through Developer 1's `Core` interfaces.

---

## 3. Contract & Decision Discipline

1. **Contract-First Integration:** When a module needs a new cross-module interface:
   - Inspect affected modules and submit a proposal in `docs/00_MASTER/INTEGRATION_QUEUE.md`.
   - Coordinate with the owning developer and Developer 1 (Technical Director).
   - Only once recorded as `APPROVED` in `docs/00_MASTER/API_CONTRACTS.md` and `docs/00_MASTER/DECISION_LOG.md` may dependents treat it as stable.
2. **No Invented Gameplay Rules:** Missing design rules in `GDD.md` must be flagged to the human developer with technical implications and alternatives — never invented by an AI assistant.
3. **Architecture & Security:**
   - All gameplay outcomes (damage, hit validation, loot drops, economy transactions, quest progress, equipment stats) are **server-authoritative**.
   - Client requests are untrusted input and must pass schema, range, ownership, state, and rate-limit validation.
   - Zero circular `require()` dependencies.

---

## 4. Git Workflow

- `main`: Stable release branch. **Never commit directly to `main` unless explicitly authorized by the human lead.**
- `develop`: Active integration branch.
- `feature/<dev-or-scope>-<short-name>`: Isolated task branches created from `develop`.
- Before editing: verify current branch, `git status`, pull/fetch latest `develop`, and inspect recent commits.
- Never overwrite uncommitted changes. Use Pull Requests targeting `develop` for reviewable changes.

---

## 5. Module Lifecycle Statuses

Every module in `docs/00_MASTER/MODULE_STATUS.md` and module documentation must use ONLY these statuses:
- `PLANNED`
- `IN_PROGRESS`
- `IMPLEMENTED`
- `TESTED`
- `INTEGRATED`
- `APPROVED`

Do not mark a module `TESTED` or `INTEGRATED` without recorded verification results across the applicable testing layers defined in `docs/00_MASTER/GLOBAL_RULES.md`.
