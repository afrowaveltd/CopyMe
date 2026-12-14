# Active rescue-media extension — 2026-12-14 (owner direction)

Complete CopyMe and its verified reusable contracts before DiskChecker integration. Independent DiskChecker VHDX safety fixes may continue without waiting. The owner requires a self-contained bootable rescue environment for a failing active system disk, maximal practical Linux hardware coverage, and Windows PE acquisition as fallback. Read [Rescue Environment design](docs/RESCUE_ENVIRONMENT.md) for the full acceptance contract. No MCP or RCommander integration now; keep portable interfaces open for later optional research assistance.

## Additional dependency-ordered tasks

- [ ] CM-09 System disk planning: allow active source selection for offline plan only, safe hardware inventory and identity, no weakening of live disk protection. Depends on CM-01.
- [ ] CM-10 Rescue Linux: reproducible minimal Debian-based candidate, broad kernel/firmware, self-contained TUI and offline boot, no internal automount/swap; evaluate alternatives if necessary. Depends on CM-06 capabilities; media build/VM work may start in parallel.
- [ ] CM-11 Portable handoff: versioned plan, manifest, range map, journal and cross-OS identity; local protected metadata, untrusted input validation, fresh confirmation. Extend CM-04/05, not a duplicate format.
- [ ] CM-12 USB builder: explicit device selection and overwrite confirmation, protection and fresh identity, verified image write and writable workspace, reusable manual rescue. Depends on CM-09/10/11.
- [ ] CM-13 Boot: hybrid UEFI/BIOS media, one-time confirmed BootNext where supported, manual fallback/legacy MBR, Secure Boot and rollback acceptance. Depends on CM-12.
- [ ] CM-14 Hardware compatibility: broad modules/firmware, controller inventory and versioned verified catalog, redistributable licensing. Start with CM-06/10.
- [ ] CM-15 Driver import: offline removable media, ABI/architecture/dependencies/signature/provenance checks, rescan, diagnostics; optional explicitly authorized online lookup. No arbitrary privileged code execution. Depends on CM-14.
- [ ] CM-16 Adaptive compatibility: supported transport fallback, slow safe reads, bounded retries/reconnect and temperature; reuse CM-03/04. No blind resets.
- [ ] CM-17 Firmware access research: isolated BIOS/UEFI acquisition feasibility; exploratory non-blocking unless owner separately approves a supported implementation. Never promise universal access.
- [ ] CM-18 Windows fallback: Windows/PE vendor driver capture to independent RAW/VHDX with identical manifest/journal; verify actual runtime, licensed local PE builder if necessary, cross-platform reconstruction. Depends on CM-03/04/05/11.
- [ ] CM-19 Offline end-to-end acceptance: VM and owner-authorized hardware matrix, actual boot of migrated Windows with original disconnected, partial/corrupt/failure scenarios; complete applicable CM-08 gates and all supported rescue workflows before downstream integration. Record unsupported hardware honestly.

CM-01 remains the first task. CM-08 is the baseline acceptance gate, not permission to release before CM-19. CM-17 research can be deferred with documented findings. Preserve existing plan and safety restrictions below.

---

# CopyMe implementation plan — 2026-12-14

Owner-approved direction: finish the standalone migration tool and make its reusable capabilities available to [DiskChecker](https://github.com/afrowaveltd/DiskChecker) before its Avalonia 1.0 acceptance. CopyMe never needs DiskChecker. Integration is optional for standalone CopyMe; DiskChecker must not expose unverified capabilities as ready. See [DiskChecker plan](https://github.com/afrowaveltd/DiskChecker/blob/master/IMPLEMENTATION_PLAN.md). Existing CLI, safety policy and documented limitations remain authoritative until explicitly changed.

## Dependency-ordered queue
- [ ] CM-01 Baseline/audit: inspect actual CI, build and test commands, exact counts, planner/executor, source takeover, identity, target empty checks, boot and DISM contracts. Regression-first for discovered defects. Reject incompatible logical-sector geometry unless a proven filesystem-aware conversion exists. Verify license/provenance before packaging.
- [ ] CM-02 Windows acceptance: isolated synthetic VHDX/VM fixtures for GPT/MBR, NTFS allocation clone, WIM shrink, EFI/BIOS boot, ACL/ADS/hardlinks/reparse/sparse/EFS limitations, encrypted/dirty volumes, failed capture and target capacity. Validate actual boot separately; no host disk writes. Hardware gate remains owner-controlled.
- [ ] CM-03 Rescue engine: separate from strict lossless copy. Read accessible ranges first; defer stalls, subdivide down to logical sectors, bounded retries/reverse pass where justified, cancellation, timeout/native drain and device-scoped recovery. No writes to original; no implicit repairs. Persist exact unrecovered ranges, distinguish skipped free space from unreadable data, never declare partial recovery lossless. Prefer working image for failing source before filesystem reconstruction.
- [ ] CM-04 Resume: durable versioned range journal, source/target/image identity and geometry, verified checkpoints after durable writes, safe reconnect and explicit resume; reject changed identity or stale map. Fault-injection tests for crash, USB removal, disk substitution, full destination and cancellation. Never replay unsafe writes automatically.
- [ ] CM-05 Shared image contract with DiskChecker: RAW and standards-compliant VHDX, logical/physical sectors, exact virtual length, independent native Windows/QEMU read-only attach and byte verification, durable SHA-256 manifest and incomplete states. Agree API/version, migration fixtures and compatibility before implementation; avoid duplicating DiskChecker's pending VHDX fixes. Restore verified images without mutating original; no unsafe legacy inference. Publish pinned library/package only after gates and owner approval.
- [ ] CM-06 Linux backend: safe enumeration, mounted/system/stacked-device guards, block I/O, read-only takeover; supported filesystem-aware strategies with explicit capability limits (NTFS/ext4 etc. only after demonstrated support), independent image tests. No unsupported shrink or boot promises.
- [ ] CM-07 Consumer contract: structured progress, cancellation, error and verification results; distinguish exact clone, allocated-range clone, resized filesystem migration and partial rescue. Provide dry-run plan, target identity, per-partition minimum capacity and explicit confirmation. No UI dependency. Pin accepted version and coordinate DiskChecker integration (DC-CM).
- [ ] CM-08 Acceptance: complete Windows/Linux integration matrix for supported capabilities, owner-authorized disposable physical disks, actual boot and file/metadata checks, source unchanged evidence; no release without owner acceptance.

## Working rules
Independent agents may work on disjoint slices after agreeing shared contracts and ownership. Do not assume a pending cross-repo PR is merged. Record exact upstream revision, API compatibility and blockers in both status/handoff files. A blocked hardware gate does not prevent independent synthetic test or documentation work. Scope changes require owner approval. Preserve earlier evidence; check off only verified tasks.
