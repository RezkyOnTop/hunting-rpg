# Module Docs — Combat, Monsters & Hunting Environments

- **Owner:** Developer 2
- **Owned Paths:** `src/server/Combat/`, `src/server/Monsters/`, `src/server/World/`, combat client controllers under `src/client/`
- **Responsibilities:** Combat mechanics, weapons, monster AI, monster lifecycle/spawning, hunting environments.

## Integration Rules
- Read player combat loadouts/stats only via approved contracts in `docs/00_MASTER/API_CONTRACTS.md`.
- Register all client-server remotes via Core's `RemoteRegistry`.
- Emit server-verified monster defeat events (`encounterId` + participants) to Developer 3; never access `DataStoreService` or mutate player inventory directly.

## Required Module Spec Template
Every major module doc added here must record:
`Purpose`, `Owner`, `Files`, `Public APIs`, `Dependencies`, `Data structures`, `Security implications`, `Testing requirements`, `Known limitations`, and `Implementation status`.
