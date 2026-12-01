# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`███████░░░░░░░░░░░░░ 33%`

- **Overall Progress:** ~33% — estimated honestly. The recompilation toolchain, static analysis, multi-module memory mapping, cross-module relocation, differential validation, indirect control flow and a resolved direct-call graph exist. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.20 — COMPLETE (foundation). Multi-module address space and cross-module relocation.

- **Latest Achievement:** All four real modules now live at the same time in one guest address space, at distinct, non-overlapping, page-aligned bases that the runtime's own allocator chooses from each module's measured size — no base is hand-picked. Every relocation in every module is now classified and, when resolvable, applied and independently re-verified across module boundaries: of 36,512 real records, 36,504 are applied with zero mismatches, and the only 8 that remain unresolved are external shader-compiler symbols that no module in the corpus defines. The records the shipped metadata never carried — the 12,157 dynamic import slots — are now decoded from each module's own tables and processed. Every global-table slot is traced to an exact provider, and a wrong-but-plausible value (a double base, a dropped addend, an offset mistaken for an address) is provably rejected by an independent model.

- **Completed:**
  - **M2.8–M2.9** — Native runtime prototype and host-side execution harness.
  - **M2.10** — Host differential validation of generated code against a reference model.
  - **M2.11** — First validated generated translation unit with dispatch.
  - **M2.12** — Second batch of validated functions.
  - **M2.13** — Data-segment mapping audit and base-address strategy decision.
  - **M2.14** — Base-0 data/BSS mapping, closure generation, differential robustness validation, call-site audit, and ARM64 immediate-semantics repair.
  - **M2.15** — Whole-module read-only audit; repair of extended-register ordering, non-LSL register shifts, 32-bit count-leading-zeros / bit-reversal, memory sign-extended index handling, PC-relative address generation, and division-by-zero undefined behaviour; independent oracles for each; plus a validated manifest-boundary tightening.
  - **M2.16** — Accelerated-coverage audit (read-only): measured the real instruction surface across all four modules, independently verified the previously agreement-only semantics classes with a from-scratch ARM64 model, and produced a ranked boot-readiness roadmap. No source, artifact or baseline was changed.
  - **M2.17** — Control-flow spine: ARM64 indirect branch and indirect call support across oracle, reference interpreter, emitter and runtime registry, with a fail-closed resolver and deliberately no silent target redirection.
  - **M2.18** — Direct-call closure (338 unresolved calls → 0, with exact-address classification and no nearest-match fallback) and the module entry point: independently bounded from dynamic metadata, generated with its two structurally-verified import trampolines, wired into the build, and executed on the host including its table-driven indirect call.
  - **M2.19 (partial)** — Real NSO-backed segment mapping and BSS at true virtual addresses; real relocation application and independent re-verification for one module; real dynamic-import slot/symbol provenance; real initialisation tables read and validated. Blockers measured, not assumed.
  - **M2.20** — Multi-module address space: the single-owner placement restriction is gone, all four modules are placed simultaneously at allocator-chosen distinct bases, and relocation targets are now module-relative (guest = base + offset) so a record is correct at any base. Full cross-module relocation: both the static relocation table and the dynamic import-slot table are enumerated and processed for every module, with exact provider resolution and fail-closed handling of ambiguity and missing symbols. Independent oracle and cross-checks agree on every written slot.

- **Next:** With all modules coexisting and every resolvable reference bound, the two remaining gaps are measurable: the initialisation handlers are still absent from every manifest (so none can be emitted or executed), and the external shader-compiler imports have no provider in the corpus. Bringing the initialisation handlers into an emitted manifest is the next concrete step toward running a module's own start-up.

- **Remaining:** Module self-initialisation, Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
