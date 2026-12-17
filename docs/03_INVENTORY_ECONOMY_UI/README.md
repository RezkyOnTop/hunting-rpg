# Module Docs — Inventory, Equipment, Loot, Quests, Economy & UI

- **Owner:** Developer 3
- **Owned Paths:** `src/server/Inventory/`, `src/server/Loot/`, `src/server/Economy/`, `src/server/Quests/`, `src/client/UI/`
- **Responsibilities:** Inventory storage, item definitions, equipment equipping, loot rolls/grants, quest progression, currencies/shops/crafting, and client UI.

## Integration Rules
- Persist all profile mutations exclusively through Core's `DataService` with unique `operationId` keys for duplicate reward prevention.
- Validate equipment stat scaling against Core's `ProgressionService`.
- Never trust client loot/damage/currency claims; register all UI/shop remotes through Core's `RemoteRegistry`.

## Required Module Spec Template
Every major module doc added here must record:
`Purpose`, `Owner`, `Files`, `Public APIs`, `Dependencies`, `Data structures`, `Security implications`, `Testing requirements`, `Known limitations`, and `Implementation status`.
