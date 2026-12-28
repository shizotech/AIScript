# roadmap — new_language_design

## Direction
Design a new AI-first language ("AIScript", working title) and de-risk each concept with prior-art research before writing a compiler spec.

## Phases
- R: research prior art (blood, rattle, shizoscript3, landscapes) -> findings in `research/*.md`, decisions folded into README.
- 1: spec — grammar, type system, contracts, ownership model, tool protocol.
- 2: prototype — parser + AST + outline tool + minimal checker + hello-world codegen.
- 3: modules — memory model, borrow check, C interop, incremental compile daemon.
- 4: flow tier — syntax, stdlib, concurrency, hot reload.
- 5: hardening — conformance suite, AI benchmark.

## Key discoveries
- (none yet — research in progress)

## Deferred / open investigations
- Codegen backend choice (LLVM vs Cranelift vs QBE vs own) and incremental compilation architecture — `research/codegen_backend.md` (deferred, not blocking; fold into blood findings).
- High-tier memory management (GC vs refcount vs arena) and safe borrowing from managed data — later topic.
