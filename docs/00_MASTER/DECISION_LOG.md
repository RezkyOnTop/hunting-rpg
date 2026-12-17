# Architectural & Design Decision Log — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> Every significant architectural or gameplay decision affecting multiple modules must be recorded here before dependents rely on it.

---

## Approved / Established Decisions

### `DEC-001` — Dedicated Public GitHub Repository & Branch Structure
- **Date:** 2026-12-18
- **Status:** `APPROVED`
- **Context:** Workspace `c:\Users\rezky\Documents\Eksperimen\ag` belonged to an unrelated Android project (`tv-kita`), while Roblox Studio held an empty cloud place (`RPG_Combat`, Place ID `97800934744983`).
- **Decision:** Created a dedicated public GitHub repository (`https://github.com/RezkyOnTop/hunting-rpg`) cloned locally to `C:\Users\rezky\Documents\Eksperimen\hunting-rpg` with `main` (stable) and `develop` (integration) branches.
- **Implications:** All three developers and AI assistants work from `feature/*` branches off `develop`, preserving GitHub as the single source of truth.

### `DEC-002` — Server-Authoritative & Contract-First Core Architecture
- **Date:** 2026-12-18
- **Status:** `APPROVED` (per Project Charter)
- **Decision:** Enforce acyclic dependency flow (`Dev 2` & `Dev 3` → `Dev 1 Core`), central `RemoteRegistry`, single player lifecycle owner, and atomic idempotent persistence.

---

## Open Technical Decisions (Awaiting Human Approval)

### `DEC-TECH-001` — Code Sync & Tooling Workflow (Rojo vs. Studio Script Sync)
- **Status:** `OPEN`
- **Context:** Local machine currently has `git` and `gh`, while `rokit`, `rojo`, `selene`, `stylua`, `luau-lsp`, and `lune` are not installed. Studio place `RPG_Combat` currently has Team Create active (`RezStoreST`, `AksaBaswara`).
- **Options:**
  1. **Rokit + Rojo (`default.project.json`) [Recommended]:** Git owns all scripts/configs; Studio/Team Create owns maps, 3D assets, and UI; each developer syncs to an isolated dev place (`servePlaceIds`), with `sourcemap.json`, `selene`, `stylua`, and `luau-lsp` gating PRs.
  2. **Roblox Studio Script Sync:** Sync scripts directly with Studio Team Create without installing Rojo (simpler setup, but lacks Rojo `sourcemap.json` / multi-place isolation and risks Team Create vs. Git merge overwrite conflicts).

### `DEC-TECH-002` — World Place Topology (Single-Place vs. Multi-Place)
- **Status:** `OPEN`
- **Options:**
  1. **Single-Place (`StreamingEnabled`):** Hub + hunting zones in one place. Simpler session locking and zero teleport error handling.
  2. **Multi-Place Universe (Hub + Reserved Hunt Servers):** Uses `TeleportAsync` + `TeleportOptions.ReservedServerId` + Access Control "Secure within universe only". Better encounter isolation/FPS at scale, but requires cross-place session lock release/re-acquire and `MemoryStore` party ticket handoff.

### `DEC-TECH-003` — Combat Authority & Input Model
- **Status:** `OPEN`
- **Options:**
  1. **Classic Server-Validated `RemoteEvent`s + `InputAction`:** Client sends attack intents; server validates range, angle/cone, line-of-sight, cooldown token bucket, and active weapon state.
  2. **Roblox Server Authority (`Workspace.AuthorityMode = Server`):** Uses `RunService:BindToSimulation()` and `InputAction` with client prediction & rollback across a shared `ReplicatedStorage` simulation module.

### `DEC-TECH-004` — DataStore Session Locking Implementation
- **Status:** `OPEN`
- **Options:**
  1. **Adopt Maintained Library (ProfileStore / DocumentService)** wrapped behind `Core/DataService`.
  2. **Custom `UpdateAsync` Session-Lock & Migration Engine** owned directly in `ServerScriptService/Core/`.

---

## Open Gameplay Decisions (Cross-Referenced from `GDD.md`)

| ID | Topic | Status | Impacted Modules |
| --- | --- | --- | --- |
| `DEC-GAME-001` | Hunt session & party structure | `OPEN` | Core Lifecycle, Dev 2 World/Monsters, Dev 3 UI |
| `DEC-GAME-002` | Equipment slots & mid-combat swap rules | `OPEN` | Core Progression, Dev 2 Combat, Dev 3 Inventory/UI |
| `DEC-GAME-003` | Equipment progression & upgrade model | `OPEN` | Core Progression & DataSchema, Dev 3 Crafting/UI |
| `DEC-GAME-004` | Currencies & economic sinks | `OPEN` | Core DataSchema, Dev 3 Economy/Shop/UI |
| `DEC-GAME-005` | Multiplayer loot distribution & anti-leech | `OPEN` | Dev 2 MonsterLifecycle, Dev 3 Loot/Quests, Core Idempotency |
| `DEC-GAME-006` | Faint/death penalty & weapon archetypes | `OPEN` | Dev 2 Combat/Monsters, Core Lifecycle |
