# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`██████░░░░░░░░░░░░░░ 30%`

- **Overall Progress:** ~30% — estimated honestly. The recompilation toolchain, static analysis, memory mapping, differential validation, indirect control flow and a resolved direct-call graph exist. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.18 — COMPLETE. Direct-call dependency closure and the module entry point.

- **Latest Achievement:** The unresolved direct-call graph is closed — every one of the 338 calls that blocked code generation now resolves to a known function, leaving zero unknown targets across 648 verified function ranges and 578 direct call/tail edges. Boundary ambiguities were settled from the manifests that actually produced shipped artifacts rather than by guessing. The module entry point taken from the binary's own dynamic metadata is now emitted, built into the native library, and executed on the host: it runs its two import trampolines and its table-driven indirect call to completion with the stack restored, and aborts with a diagnostic when no resolver is installed. That indirect call is the first real indirect site ever exercised.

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

- **Next:** Extend the executed entry path beyond initialisation — the initialisation handlers it walks are reached through an indirect table whose real contents live in the game's data segment, so the next blocker is data mapping and the OS surface those handlers call, not more instruction coverage.

- **Remaining:** Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
