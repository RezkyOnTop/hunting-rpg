# Game Design Document (GDD) — Hunting RPG

> **Status:** `DRAFT — AWAITING HUMAN DESIGN DECISIONS`  
> **Rule (Decision Authority):** No AI assistant may invent gameplay rules. Only established facts from the project brief are recorded below; every unresolved gameplay choice is documented as an open decision for human approval.

---

## 1. Established Project Foundations

From the project charter:
- **Genre:** Large-scale multiplayer **Hunting RPG** on Roblox.
- **Core Pillars:**
  1. **Equipment-based progression** (Core Engineer + Inventory/Equipment).
  2. **Combat, weapons, monster AI, monster lifecycle, and hunting environments** (Developer 2).
  3. **Inventory, items, equipment, loot, quests, economy, and player interface** (Developer 3).
  4. **Server-authoritative multiplayer & reliable persistence** (Developer 1).

---

## 2. Open Gameplay Decisions (Require Human Approval)

Each missing gameplay rule below has direct architectural impact on `DataService`, `EquipmentProgression`, `API_CONTRACTS.md`, and `GlobalConfig`.

### `DEC-GAME-001` — Hunt Session & World Structure
- **Missing Decision:** Are hunting zones seamlessly connected inside one open world, or instanced per party via hub-to-hunt teleports? What is the maximum party/instance player count?
- **Technical Implications:**
  - Determines single-place vs. multi-place teleport architecture (`TeleportAsync`, `ReservedServerId`, `MemoryStore` party tickets).
  - Determines whether DataStore session locks need rapid cross-place handoff and how monster scaling/agro behaves with multiple players.
- **Alternatives:**
  1. **Single-Place Open Zones:** Hub + multiple hunting zones in one `StreamingEnabled` place; simpler session locking and no teleport failures.
  2. **Hub + Instanced Hunt Places:** Dedicated hunting instances via `TeleportOptions.ReservedServerId`; isolates boss encounters and improves server frame budgets, at the cost of cross-place teleport & session-lock handoff complexity.
  3. **Single-Place Sub-Arenas / Virtual Instances:** One place with separated hunting zones/arenas and per-encounter state tracking.

### `DEC-GAME-002` — Equipment Slots & Loadout Schema
- **Missing Decision:** Which equipment slots exist, and can players swap equipment during combat or only in safe zones/hub?
- **Technical Implications:** Defines the persistent `Loadout` schema in `PlayerProfile`, stat aggregation inputs in `EquipmentProgression`, and weapon validation in Combat.
- **Alternatives:**
  1. **Minimal Core Set:** `Weapon`, `Armor` (single body piece), `Accessory/Charm`.
  2. **Classic Hunting Set:** `Weapon`, `Head`, `Chest`, `Legs`, `Charm/Talisman`, plus optional `ConsumableQuickSlots`.
  3. **Multi-Weapon Loadout:** `PrimaryWeapon`, `SecondaryWeapon`, `ArmorSet`, `Charm`.

### `DEC-GAME-003` — Equipment-Based Progression Mechanics
- **Missing Decision:** Does player combat power come **purely** from crafted/upgraded equipment, or is there also player XP/rank/hunter-level gating? How are upgrades performed (linear `+1..+N` enhancement, tier evolution, material crafting, or random substat rolls)?
- **Technical Implications:**
  - Directly governs `ProgressionService` stat formulas, DataStore item instance structure (stackable template IDs vs. unique GUID items with per-item stats/levels), and upgrade transaction validation.
  - Note: If random rolls or paid random boxes exist, Roblox `PolicyService` and odds disclosure compliance apply.
- **Alternatives:**
  1. **Pure Equipment Crafting & Linear Tiers:** Power comes strictly from crafted weapons/armor + deterministic material upgrade levels (matches "equipment-based progression" most cleanly).
  2. **Equipment + Hunter Rank Gate:** Equipment provides stats, while Hunter Rank unlocks higher-tier hunts and crafting recipes.
  3. **Unique Instance Gear (GUIDs + Affixes):** Each piece stores individual upgrades/rolls (higher DataStore payload and stricter anti-duplication tracking).

### `DEC-GAME-004` — Economy & Currencies
- **Missing Decision:** What currencies exist (soft currency, premium/special currency, hunt tokens), how are they earned, and what are the primary sinks (crafting fees, repairs, consumables, shop)?
- **Technical Implications:** Defines `Wallet` schema, server-side overflow/negative checks, analytics economy instrumentation, and Developer Product / Game Pass hooks (if monetized).
- **Alternatives:**
  1. **Single Soft Currency (`Gold`/`Zenny`) + Monster Materials:** Simple economy focused on hunting and crafting.
  2. **Soft Currency + Hunter Guild Points/Tokens:** Separates general crafting gold from quest/bounty progression rewards.

### `DEC-GAME-005` — Multiplayer Loot Distribution & Anti-Leech Rules
- **Missing Decision:** When multiple players defeat a monster, how is loot awarded?
- **Technical Implications:** Defines the exact payload Developer 2 must send to Developer 3 on monster death (`damageContributions`, `lastHitUserId`, `participants`) and how `operationId` deduplication keys are generated per recipient.
- **Alternatives:**
  1. **Personal Instanced Rolls for Eligible Contributors:** Every player meeting a minimum damage/participation threshold gets an independent loot roll (prevents ninja-looting and simplifies inventory locking).
  2. **Weighted Contribution Bonus:** Everyone meeting threshold gets base drops, plus bonus roll tiers for top damage/part-breaks.
  3. **Shared World Drops:** Physical/claimable drops in workspace (higher risk of race conditions, griefing, and theft).

### `DEC-GAME-006` — Hunt Failure, Player Death & Combat Style
- **Missing Decision:** What happens when a player's HP reaches zero during a hunt (respawn at camp, shared party cart/faint limit, hunt failure)? What weapon archetypes exist (melee, ranged, magic)?
- **Technical Implications:** Shapes Combat state machine, `LifecycleService` respawn handling, monster reset/leashing rules, and hit-validation tolerances (`melee` vs. `projectile`).
- **Alternatives:**
  1. **Camp Respawn with Cooldown / Faint Limit:** Matches traditional hunting RPGs (e.g., 3 shared party faints fails the hunt, or individual respawn timer without rewards penalty).
  2. **Individual Respawn at Nearest Camp:** Monster HP persists unless all nearby hunters wipe/leave range.
