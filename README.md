# Hunting RPG (`hunting-rpg`)

A collaborative, server-authoritative Roblox Hunting RPG project developed by three engineers and their AI assistants through one shared GitHub repository.

> **Project Stage:** Stage 0/1 — Governance, Architecture & Contract Bootstrap.  
> No gameplay Luau modules have been implemented yet. See [`docs/00_MASTER/MODULE_STATUS.md`](docs/00_MASTER/MODULE_STATUS.md) and [`docs/00_MASTER/DECISION_LOG.md`](docs/00_MASTER/DECISION_LOG.md) for current progress and open decisions.

---

## Team Ownership

- **Developer 1 — Technical Director & Core Engineer:** Core architecture, player data & DataStore persistence, session locking & migration, equipment progression foundations, global config, remote registry, shared interfaces, multiplayer foundations, and `docs/00_MASTER/`.
- **Developer 2 — Combat & World Engineer:** Combat, weapons, monster AI, monster lifecycle, and hunting environments.
- **Developer 3 — Progression & Interface Engineer:** Inventory, items, equipment, loot, quests, economy, and UI systems.

---

## Repository Structure

```text
hunting-rpg/
├── AGENTS.md                        # Mandatory rules for all developers & AI assistants
├── README.md                        # Project overview & workflow
├── GDD.md                           # Game Design Document (facts + open decisions)
├── CHANGELOG.md                     # Versioned repository & system changes
├── docs/
│   ├── 00_MASTER/                   # Central architecture, contracts, rules, status, queue
│   ├── 01_CORE/                     # Developer 1 module documentation
│   ├── 02_COMBAT_MONSTERS/          # Developer 2 module documentation
│   └── 03_INVENTORY_ECONOMY_UI/     # Developer 3 module documentation
├── src/
│   ├── server/
│   │   ├── Core/                    # Dev 1 — ServerScriptService/Core/
│   │   ├── Combat/                  # Dev 2 — Combat, weapons, monsters, environments
│   │   └── Economy/                 # Dev 3 — Inventory, items, loot, quests, economy
│   ├── shared/                      # ReplicatedStorage/Shared/ (DTOs, config, contracts)
│   └── client/                      # StarterPlayerScripts / UI & client controllers
└── tests/                           # Static/unit/integration test suites
```

---

## Roblox Studio Context

- **Observed Studio Place:** `RPG_Combat`
- **Place ID:** `97800934744983`
- **Universe ID:** `10789483642`
- **Studio State (at Stage 0 bootstrap):** Empty cloud place (0 scripts; default `Baseplate` + `SpawnLocation`).
- **Sync & Toolchain Status:** `git` is configured; Roblox CLI tooling (`rokit`, `rojo`, `selene`, `stylua`, `luau-lsp`, `lune`) is not yet installed and awaits `DEC-TECH-001` (Rojo vs. Studio Script Sync).

---

## Central Documentation Index

- [`AGENTS.md`](AGENTS.md) — AI & collaborator operating rules
- [`GDD.md`](GDD.md) — Game design specification & pending gameplay decisions
- [`docs/00_MASTER/MASTER_ARCHITECTURE.md`](docs/00_MASTER/MASTER_ARCHITECTURE.md) — System architecture, lifecycle, persistence & security
- [`docs/00_MASTER/API_CONTRACTS.md`](docs/00_MASTER/API_CONTRACTS.md) — Cross-module interfaces & remote registry
- [`docs/00_MASTER/GLOBAL_RULES.md`](docs/00_MASTER/GLOBAL_RULES.md) — Luau standards, error handling, logging, security & testing
- [`docs/00_MASTER/DECISION_LOG.md`](docs/00_MASTER/DECISION_LOG.md) — Architectural & design decisions (open & approved)
- [`docs/00_MASTER/MODULE_STATUS.md`](docs/00_MASTER/MODULE_STATUS.md) — Module implementation & verification tracking
- [`docs/00_MASTER/INTEGRATION_QUEUE.md`](docs/00_MASTER/INTEGRATION_QUEUE.md) — Pending contract requests & integration handoffs
