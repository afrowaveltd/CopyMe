# CopyMe implementation status — 2026-12-14

Baseline inspected: main `9c8608b11bde2bb54f60f255b725cc73eb826f1b`. Repository contains .NET 10 Core, Platform.Image, Platform.Windows and CLI projects; no Linux hardware backend. README reports 119 automated tests; older limitations doc reports 112. Neither count has been rerun in this planning session; reconcile against live CI. No hardware acceptance established.

Implemented in source: GPT/MBR planning, NTFS allocation-aware copy, WIM/DISM shrink, raw partition clone, source takeover and identity guards, simulation, verification and Windows boot preparation. Native Windows/physical/boot acceptance remains pending. CopyEngine currently performs synchronous ReadAt/WriteAt; no adaptive bad-sector rescue or persisted resume. Planner warns on differing sector sizes; safety of filesystem conversion is unproven. WIM verification is not equivalent to full source byte hash. See docs/OMEZENI.md.

New approved work: CM-01–08 in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md); downstream [DiskChecker](https://github.com/afrowaveltd/DiskChecker). No production code, package, tests or release changed in this planning update. No claim of fresh test success.

Next: CM-01, record actual baseline and focused red regression for the first confirmed safety defect; coordinate image contract with DiskChecker agent. See [DevelopmentHandoff.md](DevelopmentHandoff.md).
