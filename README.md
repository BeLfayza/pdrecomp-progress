# Party Dash Android Recompilation

## TARGETING GAME BOOT

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`███████▊░░░░░░░░░░░░ 38%`

- **Overall Progress:** ~38% — estimated honestly. Recompilation toolchain, static analysis, multi-module mapping, relocation, differential validation, indirect control flow, a resolved call graph and a verified execution engine running in the shipped arm64-v8a library exist. Boot still not reached.

- **Current Milestone:** M2.515 — PARTIAL (1.0.6 migration; `nnMain` closure 1580 functions; CRT/OS-startup chain executes into `nn::init::Start`; first boot NOT reached).
  - `nnMain` closure translated: 1580/1580 functions (main 172 / sdk 1403 / subsdk0 5); registered 1575/1580 (5 skipped), registry 1751; trap sites 696 indirect branch / 352 indirect call.
  - 1.0.6 relocations: 90,443/90,451 applied (24,358 RELA / 12,158 JMPREL / 53,935 RELR; 8 unresolved `glslc*`).
  - Constructors: 135/135 returned, 153/153 handled, 18/18 refused, 0/18 failed.
  - Entry execution reaches `nn::init::Start` (`exefs/sdk 0x105190`) → `nnosInitialize` returns → faults at `0x1051c8 blr x21` with `x21=0` (`unresolved indirect call: target=0 site=0x1051c8`).
  - Next frontier: who calls `0x105190` and why `x1/x2/x3` are zero; the call arrives through a C-level path that emits no trace step.
  - Verified: focused suites (m2131/m2136/m2158/m2413 rebased to measured 1580-closure counts); APK rebuilt and audited; full regression pending.

- **Previous Milestone:** M2.483–M2.512 — PARTIAL (1.0.6 migration, `DT_RELR` implemented, real `nnMain` translates and executes; first boot NOT reached).
- **Previous Milestone:** M2.443–M2.452 — PARTIAL (real entry point resolved from the module's own dynsym; `tbz` boundary fix; first boot NOT reached).
- **Previous Milestone:** M2.413–M2.442 — COMPLETE (production constructor execution over each module's own `DT_INIT_ARRAY`; 135/155 returned, 20/155 refused, 0/155 failed).
- **Previous Milestone:** M2.353–M2.412 — COMPLETE (guest thread/TLS context, mutex + allocator semantics, one blocked startup veneer resolved).
- **Previous Milestone:** M2.323–M2.352 — COMPLETE (content-addressed build-output cache, cold/warm A/B, loader-table correction).
- **Previous Milestone:** M2.293–M2.322 — COMPLETE (closure recovery, regression-runner observability, blocker re-attribution).
- **Previous Milestone:** M2.268–M2.292 — COMPLETE (ARM64 bitfield/extend translation landed and verified).
- **Previous Milestone:** M2.267 — COMPLETE (SDK body translation & execution closure).
- **Previous Milestone:** M2.237 — COMPLETE (blocked provider resolution & execution closure).
- **Previous Milestone:** M2.207 — COMPLETE (initialization audit, indirect-branch closure & shader dependency).
- **Previous Milestone:** M2.177 — COMPLETE (generated function registration & first original-function execution).
- **Previous Milestone:** M2.147 — COMPLETE (production startup integration).
- **Previous Milestone:** M2.117 — COMPLETE (real-module set mapped and relocated by the runtime).
