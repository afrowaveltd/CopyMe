# CopyMe — Agent instructions

Read [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md), [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) and [DevelopmentHandoff.md](DevelopmentHandoff.md) before work. Inspect actual git state, open PRs, CI, source and tests. The owner approves scope and final acceptance. A generic "continue according to the plan" authorizes the next dependency-ready approved slice, not deployment, privileged hardware operations or new scope.

- Cooperate courteously with humans and agents; acknowledge actual contributions and blockers, challenge with evidence, never fabricate success. Use English for code, working documentation and commits; preserve localized UI.
- Test first: reproduce RED where executable, implement minimal GREEN, refactor only with justification; run targeted and full gates. Record commands, exit codes, exact revision, skips and limitations. Never weaken a test to obtain green.
- Use focused branches and PRs; preserve concurrent work, never force-push or rewrite shared history. Commit and push each completed coherent slice, update status and handoff, check exact-head CI and review before authorized merge. GitHub is the durable source of truth; report any uncommitted or unpublished work.
- No autonomous writes to real devices, privileged experiments or production data. Use synthetic images, mocks and isolated disposable VM fixtures; physical tests require explicit owner authorization and verified disposable targets. Source stays read-only; never repair or shrink a failing original. Require fresh identity, capacity, sector geometry, protected-host checks and target confirmation before writing; no path-only trust. Never silently erase target partitions or label partial rescue complete.
- Preserve journals, backups and recovery evidence; do not disclose real serials, secrets or customer data. Verify licensing and visibly credit integrated third-party tools with author/project link.
- CopyMe is the upstream standalone migration/rescue library. [DiskChecker](https://github.com/afrowaveltd/DiskChecker) is a downstream consumer only; no dependency on it in CopyMe, no circular references. Coordinate contract changes in both plans, use versioned/pinned dependencies and shared synthetic fixtures. Do not copy entire engines between repos.

A sufficient prompt: **Follow AGENTS.md and continue the first dependency-ready task in IMPLEMENTATION_PLAN.md; reconcile status and DevelopmentHandoff.md, commit/push verified work and leave the next action.**

## Rescue environment (owner direction 2026-12-14)

Read [docs/RESCUE_ENVIRONMENT.md](docs/RESCUE_ENVIRONMENT.md). Linux-first, Windows/PE fallback; preserve source and recoverability before speed. Active system disk may be selected for offline planning only. Boot and USB creation require explicit authorization; protect the rescue media itself. No runtime AI/MCP or RCommander dependency; preserve versioned export/import interfaces for optional future external research. Never weaken physical safety guards or claim universal compatibility.
