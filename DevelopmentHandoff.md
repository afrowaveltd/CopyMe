# Rescue extension handoff — 2026-12-14

Read current plan amendment CM-09–19 and docs/RESCUE_ENVIRONMENT.md before implementing. Owner approved complete CopyMe first; active system disk selection is planning-only, rescue USB boots Linux TUI, one-time UEFI boot where supported/manual BIOS fallback, Windows PE capture when Linux cannot reach controller. No AI/MCP/RC dependency. First task still CM-01 baseline and safety regression; independent agent may design synthetic rescue media/VM tests or portable contract with DiskChecker. No physical writes, reboot or release authorized by this documentation change. Commit/push each verified slice and update evidence; carry all blockers forward.

---

# Development handoff — 2026-12-14

Planning baseline: main `9c8608b11bde2bb54f60f255b725cc73eb826f1b`. Read AGENTS.md, IMPLEMENTATION_PLAN.md, IMPLEMENTATION_STATUS.md, README and docs/OMEZENI.md. Owner wants an RC-style autonomous, test-first workflow and reusable migration/rescue functionality for DiskChecker before first official Avalonia release.

First agent: inspect open changes and current CI; run supported build/test commands from build.sh and workflow, record evidence, then CM-01 sector geometry and other verified safety defects. Second agent may independently prepare synthetic Windows acceptance fixtures (CM-02) or negotiate CM-05 image/API contract with DiskChecker; do not edit overlapping files without coordination. No physical tests without owner authorization. Do not claim bootability or successful rescue from simulation alone.

At every completed slice: commit/push, update status with exact SHA/PR/CI/test counts/skips, record unresolved concerns and next dependency-ready task here. If blocked, record why, preserve work, continue independent approved tasks. Cross-repo changes must be explicitly versioned and recorded on both sides. No circular dependency.

Downstream: https://github.com/afrowaveltd/DiskChecker ; plan: https://github.com/afrowaveltd/DiskChecker/blob/master/IMPLEMENTATION_PLAN.md .
