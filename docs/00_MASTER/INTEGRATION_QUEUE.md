# Integration Queue — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> Use this queue to propose, review, approve, and verify cross-module contracts and integrations before merging dependent branches into `develop`.

---

## Integration Process
1. Developer submits a contract proposal referencing affected modules and security implications.
2. Affected module owners + Developer 1 review compatibility and dependency direction.
3. Approved contracts are promoted from `PROPOSED` → `APPROVED` in `API_CONTRACTS.md` and logged in `DECISION_LOG.md`.
4. After implementation, integration must pass Layer 1–3 tests (and Layer 4 where multiplayer/performance is affected) before status becomes `INTEGRATED`.

---

## Active Queue

| Queue ID | Requested By | Target Modules | Summary | Blocking Decisions | Status |
| --- | --- | --- | --- | --- | --- |
| `INT-000` | Dev 1 | All (`Repo / Studio`) | Finalize tooling (`Rojo` vs `Script Sync`), place topology, and GDD core parameters | `DEC-TECH-001..004`, `DEC-GAME-001..006` | `BLOCKED_ON_DECISION` |
| `INT-001` | Dev 1 | Core ↔ Dev 3 ↔ Dev 2 | Approve Core `LifecycleService`, `DataService`, `RemoteRegistry`, and `ProgressionService` contracts (`API_CONTRACTS.md` §2) | `INT-000` | `PLANNED` |
| `INT-002` | Dev 2 / Dev 3 | Combat ↔ Inventory | Approve `EquipmentContract.GetCombatLoadout` (`API_CONTRACTS.md` §3.1) | `DEC-GAME-002`, `DEC-GAME-003` | `PLANNED` |
| `INT-003` | Dev 2 / Dev 3 | Monsters ↔ Loot/Quests | Approve `MonsterDefeatedEvent` payload and deterministic `operationId` (`API_CONTRACTS.md` §3.2) | `DEC-GAME-005` | `PLANNED` |
