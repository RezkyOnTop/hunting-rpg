# Module Status Registry — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> **Allowed Statuses:** `PLANNED` | `IN_PROGRESS` | `IMPLEMENTED` | `TESTED` | `INTEGRATED` | `APPROVED`

---

## Developer 1 — Core (`ServerScriptService/Core/` & `ReplicatedStorage/Shared/`)

| Module | Owner | Planned Files | Dependencies | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Shared Types & DTOs | Dev 1 | `src/shared/Core/Types.luau` | None | `PLANNED` | Blocked on `DEC-GAME-002..004` |
| Global Config | Dev 1 | `src/shared/Core/GlobalConfig.luau`, `src/server/Core/ConfigServiceWrapper.luau` | Types | `PLANNED` | Consider Roblox `ConfigService` for live tuning |
| Logger | Dev 1 | `src/shared/Core/Logger.luau` | None | `PLANNED` | Structured logging (`LogService:GetLogger`) |
| Remote Registry & Rate Limiter | Dev 1 | `src/server/Core/RemoteRegistry.luau`, `src/shared/Core/RemoteManifest.luau` | Types, Logger | `PLANNED` | Central security boundary |
| DataStore & Session Manager (`DataService`) | Dev 1 | `src/server/Core/DataService.luau`, `SchemaValidator.luau`, `Migrations.luau` | Types, Logger, GlobalConfig | `PLANNED` | Blocked on `DEC-TECH-004` & schema lock |
| Lifecycle & Admission (`LifecycleService`) | Dev 1 | `src/server/Core/LifecycleService.luau`, `Bootstrap.server.luau` | DataService, Logger | `PLANNED` | Blocked on `DEC-TECH-002` |
| Equipment Progression Core | Dev 1 | `src/server/Core/ProgressionService.luau` | Types, GlobalConfig | `PLANNED` | Blocked on `DEC-GAME-002..003` |

---

## Developer 2 — Combat, Monsters & Environments

| Module | Owner | Planned Location | Core Dependencies | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Combat Engine & Hit Validation | Dev 2 | `src/server/Combat/` | Lifecycle, Progression, RemoteRegistry | `PLANNED` | Blocked on `DEC-TECH-003` & `DEC-GAME-006` |
| Weapon Systems | Dev 2 | `src/server/Combat/Weapons/` | Combat Engine, Loadout Contract | `PLANNED` | Awaiting `API_CONTRACTS` §3.1 approval |
| Monster AI & Lifecycle | Dev 2 | `src/server/Monsters/` | Lifecycle, GlobalConfig | `PLANNED` | Emits `MonsterDefeatedEvent` (§3.2) |
| Hunting Environments & Spawners | Dev 2 | `src/server/World/` + Studio `Workspace` | Monster Lifecycle | `PLANNED` | Blocked on `DEC-TECH-002` & `DEC-GAME-001` |

---

## Developer 3 — Inventory, Loot, Quests, Economy & UI

| Module | Owner | Planned Location | Core Dependencies | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Inventory & Storage | Dev 3 | `src/server/Inventory/` | DataService, Lifecycle, Types | `PLANNED` | Uses `MutateProfile` + `operationId` |
| Equipment & Loadout Manager | Dev 3 | `src/server/Inventory/Equipment/` | DataService, ProgressionService | `PLANNED` | Exposes `GetCombatLoadout` (§3.1) |
| Loot Distribution Service | Dev 3 | `src/server/Loot/` | DataService, Inventory, GlobalConfig | `PLANNED` | Blocked on `DEC-GAME-005` |
| Economy & Crafting/Upgrades | Dev 3 | `src/server/Economy/` | DataService, ProgressionService, Inventory | `PLANNED` | Blocked on `DEC-GAME-003..004` |
| Quest System | Dev 3 | `src/server/Quests/` | DataService, Lifecycle | `PLANNED` | Listens to §3.2 defeat signals |
| Player Interface (UI) | Dev 3 | `src/client/UI/` + Studio `StarterGui` | RemoteRegistry, Shared Types | `PLANNED` | Uses `PreferredInput` for multi-device UI |
