# Party Dash Android Recompilation

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`█████░░░░░░░░░░░░░░░ 26%`

- **Overall Progress:** ~26% — estimated honestly. The recompilation toolchain, static analysis, memory mapping and differential validation exist and are proven on a small validated set of functions. A large amount of work remains before anything runs on a device.

- **Current Milestone:** M2.15 — COMPLETE. Manifest boundary and ARM64 operand-semantics audit, followed by the repair of both findings.

- **Latest Achievement:** ARM64 operand semantics verified. Two latent decoder defects — extended-register ordering and dropped non-LSL register shifts — were fixed in both the generator and the reference interpreter, and are now guarded by an independent bit-level oracle with 235 assertions plus 24 negative mutants. No shipped artifact changed behaviour; the one artifact delta is three comment lines from a validated manifest-boundary tightening.

- **Completed:**
  - **M2.8–M2.9** — Native runtime prototype and host-side execution harness.
  - **M2.10** — Host differential validation of generated code against a reference model.
  - **M2.11** — First validated generated translation unit with dispatch.
  - **M2.12** — Second batch of validated functions.
  - **M2.13** — Data-segment mapping audit and base-address strategy decision.
  - **M2.14** — Base-0 data/BSS mapping, closure generation, differential robustness validation, call-site audit, and ARM64 immediate-semantics repair.
  - **M2.15** — Read-only manifest/instruction audit across the whole module, extended-register and shifted-register operand repair, independent operand oracle, and validated manifest-boundary tightening.

- **Next:** Expand instruction coverage with the repaired operand classes, then continue toward broader closure generation.

- **Remaining:** Android compatibility, original game boot, and gameplay verification.

> Nothing in this project has been verified on a physical Android device, and the game has not been booted.
