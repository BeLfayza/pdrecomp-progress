# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`█████░░░░░░░░░░░░░░░ 25%`

- **Overall Progress:** ~25% — estimated honestly. The recompilation toolchain, static analysis, memory mapping and differential validation exist and are proven on a small validated set of functions. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.14 Phase D7 — COMPLETE.

- **Latest Achievement:** ARM64 shifted-immediate semantics verified. An independent bit-level oracle now cross-checks the whole module (11,631 / 11,631 affected instructions agree) and the regression suite passes 107 / 107 assertions.

- **Completed:**
  - **M2.8–M2.9** — Native runtime prototype and host-side execution harness.
  - **M2.10** — Host differential validation of generated code against a reference model.
  - **M2.11** — First validated generated translation unit with dispatch.
  - **M2.12** — Second batch of validated functions.
  - **M2.13** — Data-segment mapping audit and base-address strategy decision.
  - **M2.14** — Base-0 data/BSS mapping, closure generation, differential robustness validation, call-site audit, and ARM64 immediate-semantics repair.

- **Next:** M2.15 Phase A — manifest boundary and instruction semantics audit.

- **Remaining:** Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
