# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`█████░░░░░░░░░░░░░░░ 27%`

- **Overall Progress:** ~27% — estimated honestly. The recompilation toolchain, static analysis, memory mapping and differential validation exist and are proven on a small validated set of functions. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.15 — COMPLETE. Manifest boundary and instruction-semantics audit, plus repair of every defect the audit proved.

- **Latest Achievement:** ARM64 semantics verified across three defect classes. Operand extension/ordering, variable-shift handling, 32-bit bit-counting/reversal, and memory register-offset sign extension are now all fixed and guarded by independent bit-level oracles (600 assertions for the newest classes, 235 for operands, 107 for immediates), each with negative mutants that reproduce the original defects. No shipped artifact changed behaviour.

- **Completed:**
  - **M2.8–M2.9** — Native runtime prototype and host-side execution harness.
  - **M2.10** — Host differential validation of generated code against a reference model.
  - **M2.11** — First validated generated translation unit with dispatch.
  - **M2.12** — Second batch of validated functions.
  - **M2.13** — Data-segment mapping audit and base-address strategy decision.
  - **M2.14** — Base-0 data/BSS mapping, closure generation, differential robustness validation, call-site audit, and ARM64 immediate-semantics repair.
  - **M2.15** — Whole-module read-only audit, repair of extended-register ordering and non-LSL register shifts, repair of 32-bit count-leading-zeros / bit-reversal and memory sign-extended index handling, independent oracles for each, and a validated manifest-boundary tightening.

- **Next:** Extend independent-oracle coverage to the instruction classes that are still validated only by generator-vs-reference agreement, then continue toward broader closure generation.

- **Remaining:** Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
