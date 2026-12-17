# API Contracts & Remote Registry — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> **Rule:** Never assume an API exists or is stable unless its status below is `APPROVED` (and implementation status in `MODULE_STATUS.md` is at least `IMPLEMENTED`). Do not silently modify another module's public API; submit changes via `INTEGRATION_QUEUE.md`.

---

## 1. Contract Lifecycle States

- `PROPOSED`: Draft specification awaiting review by affected developers and approval by Developer 1 / Human Lead.
- `APPROVED`: Locked signature & semantics; implementing and consuming modules may build against it.
- `DEPRECATED`: Scheduled for removal; replacement contract must be linked.

---

## 2. Draft Core Contracts (`ServerScriptService/Core/`)

> **Current Status:** `PROPOSED` (Stage 0/1 Draft — zero code implemented yet)

### 2.1 `LifecycleService` (Owner: Dev 1) — `PROPOSED`
- **Purpose:** Single owner for player admission, ordered module startup/teardown, and server shutdown flush.
- **Proposed API:**
  - `LifecycleService.RegisterParticipant(name: string, priority: number, hooks: { onPlayerReady: ((Player, SessionHandle) -> ())?, onPlayerLeaving: ((Player, SessionHandle) -> ())? }): ()`
  - `LifecycleService.IsPlayerReady(player: Player): boolean`
  - `LifecycleService.GetSession(player: Player): SessionHandle?`
- **Dependencies:** `DataService`, `Logger`.

### 2.2 `DataService` (Owner: Dev 1) — `PROPOSED`
- **Purpose:** Authoritative DataStore persistence with session locking, schema versioning/migration, validation, and idempotent operation tracking.
- **Proposed API:**
  - `DataService.ReadSection(player: Player, sectionKey: string): { [string]: any }?` (read-only snapshot or controlled accessor)
  - `DataService.MutateProfile(player: Player, operationId: string, mutator: (profile: PlayerProfile) -> (boolean, string?)): (boolean, string?)`
    - *Note:* Checks `operationId` uniqueness to prevent duplicate grants/charges; rolls back in-memory state if `mutator` returns `false`.
  - `DataService.MarkDirty(player: Player): ()`
  - `DataService.RequestFlush(player: Player): (boolean, string?)`
- **Security & Reliability Notes:** Never exposes raw `DataStore` handles to Dev 2 or Dev 3.

### 2.3 `ProgressionService` (Owner: Dev 1) — `PROPOSED`
- **Purpose:** Server-authoritative computation of derived combat & hunter stats from equipped gear, upgrade tiers, and `GlobalConfig`.
- **Proposed API:**
  - `ProgressionService.ComputeCombatStats(equippedGear: { [EquipSlot]: EquippedItemSnapshot }): CombatStatSnapshot`
  - `ProgressionService.CanUpgradeEquipment(profileSnapshot: any, itemId: string, targetTier: number): (boolean, string?)`
- **Dependencies:** `GlobalConfig`, `Shared/Types`.

### 2.4 `RemoteRegistry` (Owner: Dev 1) — `PROPOSED`
- **Purpose:** Centralized declaration, rate-limiting, and schema validation for all `RemoteEvent`, `UnreliableRemoteEvent`, and `RemoteFunction` endpoints.
- **Proposed API:**
  - `RemoteRegistry.RegisterEvent(spec: RemoteEventSpec): RemoteEvent`
  - `RemoteRegistry.OnServerEvent(remoteName: string, validator: (player: Player, ...any) -> boolean, handler: (player: Player, ...any) -> ()): ()`
  - `RemoteRegistry.FireClient(remoteName: string, player: Player, ...any): ()`

---

## 3. Draft Cross-Module Contracts (Dev 2 ↔ Dev 3)

> **Current Status:** `PROPOSED` — Requires review with Dev 2, Dev 3, and Human Lead after GDD decisions (`DEC-GAME-001`..`006`).

### 3.1 Dev 3 → Dev 2: Combat Loadout Query — `PROPOSED`
- **Proposed Owner:** Dev 3 (`InventoryService` / `EquipmentService`), validated via Dev 1 (`ProgressionService`).
- **Purpose:** Allow Combat (Dev 2) to read a player's currently equipped weapon/armor and derived stats without touching Inventory/DataStore internals.
- **Proposed Signature:**
  - `EquipmentContract.GetCombatLoadout(player: Player): CombatLoadoutSnapshot?`
  - Expected snapshot fields (subject to `DEC-GAME-002`): `weaponId`, `weaponArchetype`, `equippedArmorIds`, `computedStats: CombatStatSnapshot`, `loadoutVersion: number`.

### 3.2 Dev 2 → Dev 3: Monster Defeated / Hunt Reward Signal — `PROPOSED`
- **Proposed Owner:** Dev 2 (`MonsterLifecycleService`) emits; Dev 3 (`LootService` & `QuestService`) consumes.
- **Purpose:** Trigger server-authoritative loot distribution and quest progress when a monster is defeated.
- **Proposed Payload (`MonsterDefeatedEvent`):**
  - `encounterId: string` (unique server-generated GUID for the hunt/monster instance)
  - `monsterId: string`
  - `zoneId: string`
  - `defeatedAtServerTime: number`
  - `participants: { [number]: { userId: number, damageDealt: number, partBreaks: { string }? } }`
- **Idempotency Requirement:** Dev 3 constructs deterministic `operationId = "loot:" .. encounterId .. ":" .. tostring(userId)` before calling `DataService.MutateProfile`.

### 3.3 Dev 3 → Dev 2: Consumable / Combat Buff Application — `PROPOSED`
- **Proposed Owner:** Dev 3 validates inventory consumption; Dev 2 applies active combat effect.
- **Status:** Deferred to post-Phase 2 pending `DEC-GAME-002` & `DEC-GAME-006`.

---

## 4. Remote Registry Table

*No remotes are registered yet. Every new RemoteEvent/RemoteFunction MUST be added here with direction, payload schema, rate limit, and server validation rules before implementation.*

| Remote Name | Kind | Direction | Owner | Rate Limit | Validation Summary | Status |
| --- | --- | --- | --- | --- | --- | --- |
| *(none yet)* | — | — | — | — | — | — |
