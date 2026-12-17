# Master Architecture — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> **Status:** `DRAFT / BASELINE` (Stage 0/1 Bootstrap — awaiting open decisions in `DECISION_LOG.md`)

---

## 1. Architectural Principles

1. **Server Authority:** The server owns all game state, player data, damage, monster lifecycle, loot rolls, equipment stats, quest progress, and currency changes. Clients send intents and render cosmetic feedback only.
2. **Acyclic Dependency Graph:** Dependencies flow strictly downward toward `Core` and `Shared`. Circular `require()` graphs are prohibited.
3. **Single Lifecycle Owner:** Only `Core/LifecycleService` connects to `Players.PlayerAdded`, `Players.PlayerRemoving`, and `game:BindToClose`. Domain modules register lifecycle hooks rather than racing on join/leave events.
4. **Contract-First Cross-Module Integration:** Developers 2 and 3 communicate exclusively through documented interfaces in `API_CONTRACTS.md` and `Core/RemoteRegistry`.
5. **Failure-Aware Persistence:** Saving is never assumed reliable because a save call exists; every persistence path accounts for throttling, session conflicts, shutdown timeouts, and partial failures.

---

## 2. Container & Folder Topology

```text
ReplicatedStorage/
└── Shared/
    ├── Config/           # Client-safe read-only config & enums (NO drop odds/secrets if sensitive)
    ├── Types/            # Shared Luau type definitions & DTO contracts
    ├── Contracts/        # Public interface type contracts & RemoteRegistry manifest
    └── Util/             # Pure deterministic helpers (math, table, validation)

ServerScriptService/
├── Core/                 # [DEV 1 OWNED] Bootstrap, Lifecycle, DataService, Progression, Security, Remotes
├── Combat/               # [DEV 2 OWNED] Weapons, hit validation, combat state
├── Monsters/             # [DEV 2 OWNED] Monster AI, spawning, leashing, lifecycle
├── World/                # [DEV 2 OWNED] Hunting zones, environmental hazards, spawns
├── Inventory/            # [DEV 3 OWNED] Item instances, equipment slots, storage
├── Loot/                 # [DEV 3 OWNED] Drop tables, roll orchestration, reward claims
├── Economy/              # [DEV 3 OWNED] Currencies, shops, crafting/upgrade transactions
└── Quests/               # [DEV 3 OWNED] Quest definitions, progress tracking, turn-ins

ServerStorage/
└── ServerData/           # Server-only catalogs (drop tables, monster stats, secret tuning)

StarterPlayer/
└── StarterPlayerScripts/ # Client bootstrap, InputAction bindings, Combat VFX/camera, UI controllers
```

---

## 3. Dependency Direction

```text
              ┌─────────────────────────────────────────┐
              │       ServerScriptService/Core/         │
              │  (Lifecycle, Data, Config, Progression, │
              │     RemoteRegistry, RateLimit, Log)     │
              └──────────────▲──────────────▲───────────┘
                             │              │
       ┌─────────────────────┘              └────────────────────┐
       │                                                         │
┌──────┴──────────────────────┐                     ┌────────────┴───────────────────┐
│ Dev 2: Combat / Monsters /  │ ──(contracts)─────► │ Dev 3: Inventory / Loot /      │
│ World                       │ ◄─(read loadout)─── │ Quests / Economy / UI          │
└─────────────────────────────┘                     └────────────────────────────────┘
```

### Forbidden Dependencies
- `Core` MUST NOT `require()` any module from Dev 2 (`Combat`, `Monsters`, `World`) or Dev 3 (`Inventory`, `Loot`, `Economy`, `Quests`, `UI`).
- Dev 2 MUST NOT `require()` `DataStoreService`, directly mutate `PlayerProfile`, or reach into Dev 3 internal storage tables.
- Dev 3 MUST NOT trust client claims of monster kills, damage dealt, or hits; all hunt rewards originate from Dev 2 server-verified callbacks.
- No server-only logic or unreleased catalog data may be placed in `ReplicatedStorage` (clients can dump all replicated ModuleScripts and LocalScripts).

---

## 4. Player Session & Server Lifecycle

1. **Boot Sequence (`Core/Bootstrap.server.luau`):**
   - Load `GlobalConfig` and validate static definitions.
   - Initialize `Logger`, `RemoteRegistry`, `DataService`, and `ProgressionService`.
   - Initialize registered domain services (`Dev 3` Economy/Inventory/Quests → `Dev 2` Combat/Monsters/World) in deterministic order.
   - Bind `LifecycleService` once (covering players already in `Players:GetPlayers()`).
2. **Player Join Flow:**
   - Gate admission (ban/access/version checks + `Player.Presence` readiness where applicable).
   - Acquire session lock and load player save via `DataService` (with schema validation & migrations).
   - If data load fails after bounded retries, reject/kick gracefully with a safe error message (never fall back to saving blank data over an existing profile).
   - Emit `onPlayerReady(player, session)` to Dev 3 first (hydrate inventory/equipment/quests) then Dev 2 (spawn/combat readiness).
3. **Player Leave & Shutdown Flow:**
   - Reverse teardown order (`Dev 2` → `Dev 3` → `Core` flush & release session lock).
   - `game:BindToClose`: flush all active sessions **concurrently** (`task.spawn` per player + bounded wait within the 30-second Roblox shutdown budget).
   - Connect `game.ServerRestartScheduled` (when available) to pause new encounters and pre-flush dirty profiles cleanly.

---

## 5. Player Data & Persistence Architecture

### 5.1 Storage Keying & Isolation
- **Key Format:** `User_{UserId}` (supports Roblox automated Right-to-Be-Forgotten deletion templates; passes `{ player.UserId }` in `SetAsync`/`UpdateAsync` userIds metadata).
- **Environment Isolation:**
  - Use a separate dev/staging Roblox experience for testing whenever possible.
  - Additionally suffix DataStore names when `RunService:IsStudio()` is true so Studio tests cannot corrupt production saves.

### 5.2 Session Locking & Save Safety
- Pending decision `DEC-TECH-004`: Adopt **ProfileStore / DocumentService** vs. a custom `UpdateAsync` session-lock implementation.
- Regardless of choice, the architecture mandates:
  - **Exclusive session ownership:** Active server `JobId` + heartbeat timestamp; stale locks only broken after lock TTL expires.
  - **Pure `UpdateAsync` callbacks:** No yielding, remote fires, or side-effect grants inside `UpdateAsync` transforms (Roblox may re-run the callback on contention).
  - **Pre-save validation:** Reject/sanitize `NaN`, `inf`, invalid UTF-8 strings, mixed key tables, and nesting deeper than 400 levels before calling DataStore APIs.
  - **Budget awareness:** Check `DataStoreService:GetRequestBudgetForRequestType` before non-critical background flushes; avoid per-request saves triggered by clients.
  - **Uncertain write recovery:** If a critical write returns an ambiguous failure, read back with `DataStoreGetOptions.UseCache = false` before retrying or rolling back.

### 5.3 Schema Versioning & Migration
- Every persisted profile stores `schemaVersion: number` and `lastMigrationAt: number`.
- Migrations run sequentially (`v1 -> v2 -> ... -> current`) in pure, deterministic, unit-tested functions before exposing the profile to domain modules.
- Unknown future versions (e.g., player teleported from a newer server build) must **refuse to overwrite** and prompt/kick cleanly rather than downgrading data.

### 5.4 Duplicate Reward Prevention (Idempotency)
- Cross-module rewards (monster loot, quest completion, shop grants, `ProcessReceipt` purchases) require an explicit `operationId: string`.
- Core/Data maintains a bounded ring/log of recently committed `operationId` entries inside the player's atomic save state so retries, double-triggers, or network hiccups never grant rewards twice.

---

## 6. Equipment-Based Progression Foundation

- **Separation of Concerns:**
  - **Dev 3 (Inventory/Economy)** owns *which* items/equipment a player owns, equips, crafts, or upgrades.
  - **Dev 1 (Core/Progression)** owns the canonical stat-aggregation rules (`CalculateEffectiveStats(equippedItems, upgradeLevels, globalConfig)`) and validation invariants so Combat (Dev 2) and UI (Dev 3) always observe identical numbers.
  - **Dev 2 (Combat)** reads the resulting immutable combat stat snapshot (`Damage`, `AttackSpeed`, `CritChance`, `Defense`, `MaxHealth`, `Resistances`, `WeaponArchetype`) from the server without modifying inventory data.

---

## 7. Security & Networking Foundation

- **Central Remote Registry:** All `RemoteEvent`, `UnreliableRemoteEvent`, and `RemoteFunction` instances are declared and created in one registry (`Core/RemoteRegistry`).
- **Direction Enforcement & Honeypots:** Client-bound remotes reject client fires (suspicion log); optional honeypot remotes flag probing exploiters.
- **Validation Pipeline per Incoming Remote:**
  1. Player session loaded & alive/state checks.
  2. Rate limit (per-player token bucket).
  3. Strict `typeof`, integer/finite (`math.isfinite`), string length, and array-bound checks.
  4. Server-authoritative state/ownership/range check.
- **Client-Triggered World Objects:** Any `ProximityPrompt`, `ClickDetector`, or `DragDetector` handler must re-verify `Enabled`, distance, line-of-sight, and cooldowns on the server.
- **No `InvokeClient`:** Server-to-client `RemoteFunction:InvokeClient` is banned (hang/error risk on disconnect).

---

## 8. Failure Scenarios & Testing Matrix

Every Core release must explicitly test:
1. DataStore error/throttle simulation (read fail on join, save fail on leave).
2. Double-login / server-hop session lock contention.
3. Player disconnect mid-combat / mid-loot grant / mid-upgrade.
4. `BindToClose` shutdown with multiple dirty player sessions.
5. Schema migration from prior versions + invalid/corrupt payload sanitization.
6. Duplicate `operationId` reward replay rejection.
7. Exploited client remote payloads (`NaN`, `inf`, negative quantities, mismatched types, remote spam).
