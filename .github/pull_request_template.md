## Summary
<!-- Describe what this PR changes and which module you own (Dev 1 Core / Dev 2 Combat & World / Dev 3 Inventory, Economy & UI). -->

## Target Branch
- Targeting `develop` (PRs must NOT merge unreviewed directly into `main`).

## Contract & Architecture Checklist
- [ ] Followed `AGENTS.md` and `docs/00_MASTER/GLOBAL_RULES.md` (`--!strict`, server-authoritative, no circular requires).
- [ ] Did not modify another developer's module without explicit agreement.
- [ ] Any new/changed cross-module interface is documented in `docs/00_MASTER/API_CONTRACTS.md` and `docs/00_MASTER/DECISION_LOG.md`.
- [ ] Updated `docs/00_MASTER/MODULE_STATUS.md` and relevant module docs.
- [ ] Client requests / remotes validated (type, finite check, range, ownership, rate limit).

## Testing Evidence
<!-- List exact commands/playtests actually run and observed results. Do not claim untested checks. -->
- Layer 1 (Static / Lint):
- Layer 2 (Module Unit Tests):
- Layer 3 (Cross-Module Integration):
- Layer 4 (Multiplayer / Performance):
