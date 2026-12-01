# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`██████░░░░░░░░░░░░░░ 28%`

- **Overall Progress:** ~28% — estimated honestly. The recompilation toolchain, static analysis, memory mapping and differential validation exist and are proven on a small validated set of functions. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.16 — COMPLETE. Read-only accelerated-coverage audit and boot-readiness roadmap. No source, artifact or baseline was changed.

- **Latest Achievement:** The classes previously validated only by generator-vs-reference agreement are now independently verified against a from-scratch ARM64 model — arithmetic and condition-flag production, conditional selects and their aliases, conditional branches including the full split bit-index form, conditional compare, and multiply/divide at both widths. Nine thousand-plus host-side assertions (including compiled emitted C++ compared case-by-case to the model) pass with zero failures. The same audit measured the real instruction surface across all four modules and separated cheap coverage gaps from the boot-blocking ones.

- **Completed:**
  - **M2.8–M2.9** — Native runtime prototype and host-side execution harness.
  - **M2.10** — Host differential validation of generated code against a reference model.
  - **M2.11** — First validated generated translation unit with dispatch.
  - **M2.12** — Second batch of validated functions.
  - **M2.13** — Data-segment mapping audit and base-address strategy decision.
  - **M2.14** — Base-0 data/BSS mapping, closure generation, differential robustness validation, call-site audit, and ARM64 immediate-semantics repair.
  - **M2.15** — Whole-module read-only audit; repair of extended-register ordering, non-LSL register shifts, 32-bit count-leading-zeros / bit-reversal, memory sign-extended index handling, PC-relative address generation, and division-by-zero undefined behaviour; independent oracles for each; plus a validated manifest-boundary tightening.
  - **M2.16** — Accelerated-coverage audit (read-only): measured the real instruction surface across all four modules, independently verified the previously agreement-only semantics classes with a from-scratch ARM64 model, and produced a ranked boot-readiness roadmap. No source, artifact or baseline was changed.

- **Next:** Build the control-flow spine — indirect call/branch support with a dispatch table — which is the hard dependency of every later boot milestone. Breadth work (flag-setting logicals, rotate, widening multiply, bitfield, atomics) follows once a real function graph can be called.

- **Remaining:** Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
