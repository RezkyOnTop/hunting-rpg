# Global Technical & Collaboration Rules — Hunting RPG

> **Owner:** Developer 1 (Technical Director & Core Engineer)  
> **Applies To:** Developer 1, Developer 2, Developer 3, and all AI assistants

---

## 1. Luau Coding Standards

- **Strict Type Mode:** Every `.luau` file MUST begin with `--!strict`.
- **No Legacy Task Globals:** Use `task.wait`, `task.spawn`, `task.defer`, `task.delay`. Never use deprecated `wait()`, `spawn()`, or `delay()`.
- **Time Sources:** Use `os.clock()` for durations/profiling, `DateTime.now()` / `os.time()` for UTC timestamps, and `workspace:GetServerTimeNow()` for synchronized client-server timestamps (never use `tick()`).
- **Deterministic Cleanup:** Track `RBXScriptConnection` handles and spawned tasks per owner (e.g., Trove/Janitor or explicit cleanup tables) and disconnect on `CharacterRemoving`, `PlayerRemoving`, or `Destroying`.
- **No Yielding at Module Top-Level:** A `ModuleScript` must return cleanly without yielding at require-time.
- **Frozen Configs:** Public config tables returned to consumers should be `table.freeze()`-protected (shallow/deep as appropriate) to prevent accidental runtime mutation.

---

## 2. Naming & File Conventions

- **Scripts (Rojo/file conventions when enabled):**
  - Server scripts: `*.server.luau`
  - Client scripts: `*.client.luau`
  - ModuleScripts: `PascalCase.luau` (e.g., `DataService.luau`, `RemoteRegistry.luau`)
- **Identifiers:**
  - Services / Modules / Classes / Types: `PascalCase`
  - Functions / Methods / Local variables: `camelCase`
  - Constants / Enum keys: `UPPER_SNAKE_CASE`
  - Remote names: `<Domain>_<Action>` (e.g., `Combat_RequestAttack`, `Inventory_EquipItem`)
- **IDs:** Use stable string slugs for definitions (e.g., `"iron_greatsword"`, `"rath_wyvern"`), never display names or array indices.

---

## 3. Error Handling & Logging

- **Never Swallow Errors Silently:** All external/engine boundary calls (`DataStoreService`, `MessagingService`, `MemoryStoreService`, `TeleportService`, `MarketplaceService`, `Players:BanAsync`) MUST be wrapped in `pcall` and return explicit `(ok: boolean, resultOrError: ...)` results.
- **Structured Logging:** Use Core's `Logger` (backed by `LogService:GetLogger` / standardized tags `[Module][PlayerUserId][OpId]`) — avoid noisy per-frame `print()` spam.
- **Fail Closed:** If a security check, ownership check, or DataStore load check errors or returns ambiguous state, deny the action and log a warning.

---

## 4. Security & Anti-Exploit Rules

1. **Client Payloads Are Untrusted:** Every `RemoteEvent` / `RemoteFunction` handler MUST validate:
   - `typeof(arg)` for every parameter.
   - Finite numeric checks (`arg == arg and math.abs(arg) ~= math.huge`) and integer/range bounds.
   - Maximum string length and table key/array count caps.
   - Server-side rate limiting (token bucket per player).
2. **Never Trust Client Authority Values:** Never accept damage numbers, reward amounts, item IDs without ownership verification, prices, cooldown overrides, or `isAdmin` flags from clients.
3. **Never Use `RemoteFunction:InvokeClient`:** Always use `RemoteEvent` one-way notifications instead.
4. **Prompt & Detector Validation:** Re-verify `Enabled`, distance, line of sight, and cooldowns on the server for `ProximityPrompt`, `ClickDetector`, and `DragDetector`.
5. **Replicating Secrets Prohibited:** Never put drop odds (if hidden), server validation secrets, or unreleased content inside `ReplicatedStorage` or client scripts.

---

## 5. Git, Branching & Studio Ownership Rules

- **Branches:**
  - `main`: Protected stable branch. Never commit directly to `main` without explicit lead authorization.
  - `develop`: Shared integration branch.
  - `feature/<dev>-<topic>`: All feature/fix work happens here and merges into `develop` via PR.
- **Pre-Task Git Check:** Always inspect `git branch`, `git status`, `git fetch origin`, and recent commits before editing. Never discard or overwrite uncommitted changes.
- **Studio vs. Git Boundary:**
  - Scripts and data/config modules live in Git (`src/`).
  - Maps, 3D models, animations, audio assets, and visual Studio layouts live in Roblox Studio (or explicit `.rbxm`/asset references) and must not be duplicated blindly across developers.

---

## 6. Four-Layer Testing Standard

No feature may be marked `TESTED` or `INTEGRATED` without evidence for the applicable layers:
1. **Layer 1 — Static & Lint Checks:** `--!strict` typecheck (`luau-lsp`), `selene`, `stylua --check`.
2. **Layer 2 — Module Unit Tests:** Pure Luau tests (Lune / `TestService` / Jest Roblox) covering core math, validation, migrations, state transitions, and failure mocks.
3. **Layer 3 — Cross-Module Integration Tests:** Studio playtest verifying end-to-end contracts (e.g., Combat → Monster Death → Loot → Inventory → DataStore save).
4. **Layer 4 — Multiplayer & Performance Tests:** Multi-client Studio Server & Clients test, disconnect/rejoin tests, network throttling (`Network Simulator`), and frame/memory profiling (`MicroProfiler` / `SceneAnalysisService`).
