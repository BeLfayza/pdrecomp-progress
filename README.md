# Party Dash Android Recompilation

## TARGETING GAME BOOT

A from-scratch static recompilation research project targeting *Umamusume: Pretty Derby – Party Dash* on Android.

This repository tracks progress only. It contains no game assets, no keys, and no proprietary code.

`███████▊░░░░░░░░░░░░ 38%`

- **Overall Progress:** ~38% — estimated honestly. Recompilation toolchain, static analysis, multi-module mapping, relocation, differential validation, indirect control flow, a resolved call graph and a verified execution engine running in the shipped arm64-v8a library exist. Boot still not reached.

### Current State
- `nnMain` closure translated: 1580/1580 functions (main 172 / sdk 1403 / subsdk0 5)
- Registered: 1575/1580 (5 skipped), registry 1751
- Trap sites: 696/696 indirect branch, 352/352 indirect call
- 1.0.6 relocations: 90,443/90,451 applied (RELA 24,358 / JMPREL 12,158 / RELR 53,935; 8 unresolved `glslc*`)
- Constructors: 135/135 returned, 153/153 handled, 18/18 refused, 0/18 failed
- Entry execution: reaches `nn::init::Start` (`exefs/sdk 0x105190`), `nnosInitialize` returns, faults at `0x1051c8 blr x21` with `x21=0` (`unresolved indirect call: target=0 site=0x1051c8`)

### Completed Progress
- Real-module set mapped and relocated by the runtime.
- Production startup integration.
- Generated function registration & first original-function execution.
- Initialization audit, indirect-branch closure & shader dependency.
- Blocked provider resolution & execution closure.
- SDK body translation & execution closure.
- ARM64 bitfield/extend translation landed and verified.
- Closure recovery, regression-runner observability, blocker re-attribution.
- Content-addressed build-output cache, cold/warm A/B, loader-table correction.
- Guest thread/TLS context, mutex + allocator semantics, one blocked startup veneer resolved.
- Production constructor execution over each module's own `DT_INIT_ARRAY`; 135/155 returned, 20/155 refused, 0/155 failed.
- Real entry point resolved from the module's own dynsym; `tbz` boundary fix.
- 1.0.6 migration, `DT_RELR` implemented, real `nnMain` translates and executes.
