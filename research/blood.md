# Research: Blood (anomalyco/blood)

Source: https://github.com/anomalyco/blood, default branch `dev`, snapshot v0.0.25 (2026-12), MIT.
Verified from the repo README, docs/guide/*.md, docs/compiler-workflow.md, docs/invariants.md, .github/SECURITY.md, skills/blood/SKILL.md.

## Overview

- General-purpose language compiling to native code and WebAssembly; a **self-hosted compiler** (~3.6M lines) in `compiler/`; compiler stages: syntax, resolve, check, own (ownership), codegen→LLVM, store_v2 (persistent store), emit/cc (object cache, thin LTO).
- **Early pre-alpha** (v0.0.x, no backward compat before 1.0). Windows support experimental. README warns: ownership checker has known gaps (`SECURITY.md`).
- Ships a big first-party ecosystem in the same repo: `std/`, `pkg/` (ui, http, sql, json, tls, ...), apps (`bgrep`, `bfd`, `bjq`), and `skills/blood/SKILL.md` — a *skill file for coding agents*.
- "A stupidly fast language for building anything."

## Syntax & language design (relevant to AIScript)

- `namespace a.b` per file; **no imports** (write full dot paths `std.sys.Fs.read_text`, or `@prelude` names: `Vec`, `Option`, `Result`, `Map`, `Eq`). **No `::` — dot paths only.** No semicolons; `//` and `///` only (block comments refused).
- `let` is **mutable** (no `let mut`); params are read borrows unless `mut`/`move`.
- Structs/enums: `enum Status { Open, Paid { at: u64 } }`, values `.Some(x)`/`.None`, fields have defaults, struct spread `Row { n: 6, ..old }`, shorthand `Row { next, n: 0 }`.
- Type syntax: `u8..u64`, `str`, `[T]` slice, `[T; N]` array, `Vec<T>`, `Option<T>`, `(A, B)` tuples, `view T`, `Box<T>`; function types `A -> B`, `(A, B) -> R`.
- **Methods without classes**: `fn Line.total(l: Line) -> u64` — a `T.f` taking `T` as first arg is a method; callers write `line.total()`. Constructors are `T.new`, `T.from_*`, `T.open`; companions `Owner.Companion`. No `class`, no inheritance.
- Generics: `fn twice<T>(x: T, ...)`, `<T: Trait>`, `@derive(Copy, Eq, Show, std.Json, abi.C, bind.Pack)` generates impls. Only operator traits are `std.Eq` / `std.Ord` (arithmetic built-in); no `as` — write `x.to_u64()`. **No `dyn`, no associated types, no generic trait methods** (`traps.md` — use enum, generics, or a `service` + `layer`).
- Strings: `"$name"`, `"${expr}"`; `s.push(t)` (no `+`); raw strings `r#"..."#`; no `String`/`Substring` — `str` or `std.bytes.Bytes`.
- Pattern matching: `if x is .Some(v)`, `let .Some(v) = x else { return }`, exhaustive `match` with guards; `is` for simple checks.
- Loops: `for i in 0..n`, `for x in xs` (borrow), `for x in mut xs` (edit in place), `for x in move xs` (consume); `loop (state...) { continue(...); break v }` instead of guaranteed tail calls.
- Closures inline: `xs.filter { x => x.ok }`, `retry() { refresh() }`; stored closures `fn(T) -> R` can't capture.
- Naming: a documented **lexicon** (`docs/guide/naming.md`): `as_*` (borrow-reinterpret), `to_*` (borrow→owned copy), `into_*` (consume receiver, reuse storage), `from_*` (construct/validate), `try_*` (non-blocking), `with_*`, `get_view`/`get_cloned`; types `Options`/`Config`/`Context`/`Error` spelled out; no stutter (`csv.parse_row`, not `csv.parse_csv_row`).

## Memory model & "borrow checker without lifetime syntax" (key finding)

`docs/guide/ownership.md`: **"One writer or many readers, with no lifetime syntax"** — the checker tracks *origins* of places/views.

- **Owner** (frees, `.clone()` copies) vs **View** (`view T` / `view str`, read-only borrow; plain `str`/`Vec` own) vs **Holder** (local/field/return that holds a view; loan ends at last use). `s[a..b]` is a view (also for `str`).
- Call-site modes explicit in the signature: `x: T` (read borrow), `mut x: T` (exclusive borrow, may write), `move x: T` (takes ownership). No `&'a mut` / `&T` sigils — **the mode is the parameter modifier**, not the type.
- Rules (compiler diagnostics): single-writer/many-readers; `move s` unavailable until reassigned; loan ends at holder's last use; live view blocks writes to its place (sibling fields still writable); no move out of an indexed element; returned view carries origins (`from { a, b }` sets the ceiling); locals can't escape as views; `view T` field keeps lender alive through holder move/clone; arena slices confined to their `provide { std.mem.Arena }` block.
- **Linear types**: `linear struct`/`Shared<T>` must be released/consumed once (`linear_not_consumed`); `defer` / `errdefer` run in reverse on structured exits (not traps).
- **Zero-RC buffers**: `Vec<T>`/`str` are 24-byte `{ ptr, len, cap }` (str ≤23 bytes inline); no hidden refcounting, no CoW; `Box<T>` = 8 bytes; atomics only for `Shared<T>`, `Channel`/`Sink`, `Waker`. Recursive enum cells uniquely owned. `.clone()`/`.to_owned()`/`.to_vec()` are the clone ladder.
- `std.Unsafe` + capability `ffi: Ffi { symbols: [...] }` gate unsafe FFI (packages can't get it unless granted).

## Contracts & verification

- Syntax: `fn f(x: T) -> U needs { S } fails { E }` then optional **`requires cond`, `ensures { r => cond }`** on a function; **`type Percent = u64 where self <= 100`** traps on violation with `Percent.check(n) -> Option`.
- `SECURITY.md`: "**`requires` and `ensures` are checked while the program runs. They are not proofs.**" Violations trap `requires_violation` / `ensures_violation`. `totality_violation` etc. exist.
- There is also `pkg/verify`: property testing (`verify.property` with tape seeds/shrinking/replay/regress), `verify.Model<S,A>` with drivers `explore`/`liveness`/`conform`/`linearizable`/`simulate` → `Proof` verdicts (`.Proved`, `.Bounded`, `.Sampled`, `.Violated`, `.Unknown`), plus `verify.breaks` mutation testing.
- Perf contracts: `@budget(max_steps: .., max_heap_allocs: .., max_buffer_copies: ..)` traps on violation; `@overflow(wrap)` per function.

## Effects: services + failures (big idea)

- **`fails { E }`** error rows + `fail .Bad { code: 42 }`, `?` propagates, `??` defaults, `try { .. } catch { E { .. } => v }`, `catch` arms keyed on enum variants; error types must satisfy `Discard`.
- **`needs { S }` / `service S` / `layer` / `provide { L } { .. }`**: ambient capabilities are typed *services*, resolved at compile time. Roots (`main`, tests) wire `provide`; library says `needs`. A library depending on `std.sys.Fs` gets `std.sys.MemFs` swapped in tests via `provide { std.sys.MemFs }`. Multiple layers stack (`S.Live`, `S.Auth`, `S.Log`), bundles `bundle B = { A, C }`, `layer` ops may declare `fails` and `defer`/`errdefer`.
- This is compile-time dependency injection baked into the language — the same mechanism powers testing, FFI capability granularity (`ffi: Ffi { symbols }`), and likely the "high-tier" orchestration in AIScript.

## Testing

- Inline `test "name" { ... }` blocks (in `*_tests.blood` files they may use `provide` and `?`); attributes `@tag`, `@skip`, `@timeout`, `@target(os: ..)`.
- **Deterministic seeded tests**: `(seed: u64)` runs seeds 0–7; `(seed: u64, mut t: std.Tape)` draws input and on failure **shrinks to a minimal input**, prints a `bt1_` replay token; `--replay TOKEN`, `--seeds START:COUNT`, `--fuzz N|Ns`, `--trace`. Failures report values of locals on trap.
- `assert` (checks in tests, rich `==` diff, `std.test.assert_eq`); `dbg(expr)`.
- `verify.property(...)`, `verify.check`, `verify.compare` (differential), model checking (above).
- **Test selection**: `blood test TARGET...` runs sibling `*_tests.blood` + 1-hop callers; `blood test --list` lists tests; `-k TEXT`, `--all-reaching`, `--failed`, `--last`, `--slowest`.
- `std.r#test.TempDir` (linear), `provide { std.sys.MemFs }` in-memory FS, `Clock.Test`/`Random.Fixed`/`Stdio.Capture` fresh-state layers; `std.tasks.Tasks.Deterministic` (fibers + `SimClock`) makes concurrency deterministic in tests.

## Fast incremental compilation & store

- **Store-backed language**: compiler results live in a persistent store in `~/.cache/blood` (`v1/ws/<key>/f<format>/` with results + compiled code, `objs/` object cache, thin LTO, `k2-std`, `v1/pkgs`, `v1/run`, `v1/bin-id`, `toolchain/`); `blood load` binds a checkout; `--db DIR`; cache auto-pruning to 85% over 10 GiB; `BLOOD_OBJ_CACHE=0` disables objects.
- README claim: **"Incremental checks. `blood check` reuses earlier results, and `blood test` skips tests whose results can't have changed."** In Blood's own 3.6M lines, checking a one-line change took ≈0.2s.
- Mechanisms (`docs/invariants.md`): pure/tracked queries `Stage<R>` (no ambient FS/env), every read enters a canonical `blood_core.CacheKey` (256-bit digests, length-framed/variant-tagged), store_v2 (WAL, envelopes, packs), stage IDs + object cache (`compiler/drive_core/identity/stage_identity.blood`, `compiler/emit/cc/objcache.blood`). `--read-only-store`; default driver auto-syncs disk edits to the store.
- `--self-profile` profiles compiler stages; PGO (`--pgo generate/use`); `--lto thin`; `--opt 3`; `BLOOD_THREADS`/`BLOOD_JOBS`; `BLOOD_CPU`.
- Hot reload: `--emit dylib --state-type TYPE` builds an image for a host to reload (`blood run` dev workflow, `--dev`/`--release`).

## Concurrency primitives (concrete)

- Scoped tasks: `scope { .. }` joins on exit; `scope(max_concurrency = N)`; `fork { expr }` → linear `Task<T, E>`; `all`, `race`, `race_ok`; `with_timeout(d)` cancels+joins+fails `Timeout`; `scope_token()`/`CancelSource`.
- CPU parallelism: `par_map(items, f) -> Vec<U>`, `par_for`, `par_map_dynamic`, `par_for_chunks_mut(items, chunk_len, f)` (disjoint `mut` slices), `for_n_bounded`. Workers only reach **`shareable`** services and `Mutex`/`Atomic` state.
- `std.sync.Mutex<T>` (zero-heap, re-entry/poison trap), `Atomic<T>`, `Shared<T>` (linear atomic-RC), `Channel<T>` (MPMC FIFO, linear, `.Full`/`.Closed` errors), `Sink<T>`, `WaitFlag`.
- **Deterministic testing of concurrency**: `std.tasks.Tasks.Deterministic` on VM fibers + `SimClock`; native `PoolTasks`; `--engine vm|native`; Wasm single-thread.

## FFI / C interop (concrete)

- Imports as **`extern service S { fn op(p: T) -> R = "c_symbol" }`**; `shareable extern service` for thread-safe C. Mapping rules: `[T]`/`mut [T]` → `(ptr, size_t)`; `@ptr` → flat `T*`; `@repr(C)` structs → `const S*` / `S*` / by-value; scalar out-params `mut x: T`; `Option<Ptr<T>>` nullable, `MutPtr<T>` raw; `std.ffi.CStr`; `fails { std.os.Errno }`.
- Exports: `@export("f")` / `@c_fn` (signal handlers, `signal_safe: true`); `--emit cdylib|staticlib --emit-header out.h`; `@export` returns/out-params conventions; trap codes `blood_last_trap_code`; `blood_thread_enter/leave`; `--rt-prefix`.
- Safety guards: `ffi: Ffi { symbols: [...] }` capability; external deps need `Dep { allow_ffi: true }` or `Grant`; callbacks need `allow_callbacks`; `@repr(C)`, `@repr(transparent)`; `abi.C.c_decl`/`c_header` emits C11; `@derive(bind.Pack)` for binary packing.
- **ObjC interop** built in (selectors, classes, `@objc_block`, handle structs) — the C++ story is via `abi.C` + LLVM-level C ABI + Clang-compiled C/C++ sources (`Ffi.{common,macos,linux,windows} Link { c_sources, include_dirs, c_flags, libs, ld_flags }`).
- WebAssembly: `--target wasm32-wasip1`, `wasm32-unknown-unknown --emit cdylib`, SIMD128, 1 thread.

## LLM/AI-agent orientation (key finding — directly matches AIScript's tooling goal)

- `skills/blood/SKILL.md` is a **skill document for coding agents** (installed with the language): quick "write this / not that" table, generated exact `std` signatures, CLI table, pitfalls. Its inner loop for an agent: *edit → `blood test`; finish gate `blood check` + `blood lint`;* no need to read whole projects.
- **AST/store tools exposed as CLI (with `--json`)** — exactly the "typed, parsed source" tool surface:
  - `blood show SYM [--sig|--docs|--callers|--expanded]` — print a definition (body), its docs/signature, **its callers** (references), or derive-expanded code.
  - `blood map [PATH|GLOB...] [--sig] [--docs] [--all] [--deps] [--outline] [--kind fn|type|trait|impl|test]` — module/package outline & signature search; `blood map --sig 'std.text.*'`.
  - `blood test --list` — tests that reach a definition (`blood test --list std.bytes.next_line`).
  - `blood lint --dead`, `--fix`; `blood rewrite --to VER|--pass NAME|RULES.blood` (automated source rewrites); `blood lsp` (language server for editors).
  - Diagnostics are **named codes** (`untyped_literal`, `service_wiring`, `live_view`, `moved_read_param`, ...) and machine-readable in `--json`; `--all-errors`.
- Piped output is compact; `--format=tty|compact|json`; `--read-only-store`; `blood --json check` → `{ ok, diagnostics }`.
- Naming lexicon + lint (`blood-lint.json {"lexicon": true}`) keeps codebases searchable/consistent — targets "Rust naming soup" / boilerplate.

## What AIScript should borrow (concrete)

1. **Ownership without lifetime annotations**: owner / view / holder + *origins* checker; param modes `mut`/`move` instead of `&mut`/`<'a>`; linear types + `defer`/`errdefer`; zero-RC 24-byte buffers; clone ladder (`as_/to_/into_/from_`) naming. This is the direct answer to "borrow checker safety, C++-sweet syntax".
2. **Two-tier boundary = view crossing**: `view T`/`view str` lets high-tier code pass borrowed views into low-tier module functions with zero copy without conversion classes. Owner lives on the buffer, not the view — solves the `std::string` vs custom `String` copy tax.
3. **Services (`needs`/`provide`/`layer`)**: typed, compile-time-wired capabilities. Gives both testability (swap FS/clock/tasks) and FFI-capability granularity.
4. **Contracts**: `requires`/`ensures`/`where` refinements checked at runtime (explicitly *not* proofs — so AIScript can either keep runtime checks or add static proving); `@budget`/`@overflow` as machine-checkable per-function bounds.
5. **Deterministic test machinery**: seeded tape tests with shrinking + replay tokens, `verify.property`, model checking `verify.Model` → `Proof`, mutation testing `verify.breaks`; inline `test` blocks; MemFs/TestClock/SimClock layers.
6. **Incremental compilation done as a store**: pure tracked queries with canonical cache keys; skip unchanged tests; `--dev`/release split; object cache + thin LTO; hot-reload `dylib` + state type.
7. **LLM-native tool suite already proven**: outline/map with signatures, show body, callers (references), derive expansion, test-reach listing, dead-code, rewrite, JSON diagnostics with named codes; skill-file-driven agent loop.
8. **Concurrency in scoped primitives**: `scope/fork/all/race/with_timeout` + `par_map`/`par_for_chunks_mut` (disjoint mut slices) + `shareable` service restriction; data-race safety derived from service/ownership types (no `Send`/`Sync` trait names).
9. **FFI**: C ABI as the wire (`@repr(C)`, slice/pointer mapping, errno, explicit NULL via `Option<Ptr>`), `@export` + header emission, capability tokens for FFI symbols, header-driven bind generation; C++ through Clang-compiled sources/shim.
10. **Syntax hygiene**: dot paths, no imports, no semicolons, mutable `let`, dot enum variants `Some(x)`, `T.f` methods, no `as` (explicit `to_*`), exhaustive `match`, inline closures — all readable and regular for LLMs.

## Gaps / caveats

- Pre-alpha v0.0.25: **no backward compatibility**, ownership checker "accepts some unsafe programs" (unknown which), crypto/TLS unaudited, Windows experimental.
- Contracts are runtime-checked only, no static proof claims.
- No `dyn`/associated types/generic trait methods yet; no imports (fully qualified names); no guaranteed tail calls; unseeded hash maps (HashDoS; `std.SecureMap`); stored closures can't capture.
- AIScript's high-level "flow tier" differs from Blood: Blood is one language, no separate orchestration/flow syntax, no explicit "modules vs flow scripts" split — AIScript's two-tier model is still original; Blood's primitives are the substrate.
- No exact "replace function by name" CLI (only `rewrite` rules / whole-file edits); AIScript can add a symbol-targeted replace tool on top of its AST/store.

## Sources consulted (fetched 2026-12-28)

- README.md, skills/blood/SKILL.md, docs/guide/{language,ownership,testing,concurrency,effects,ffi,perf,naming,traps}.md, docs/compiler-workflow.md, docs/invariants.md, .github/SECURITY.md, docs/guide/README.md (guide index), docs listing (docs/guide/*, docs/features).
- Raw files were downloaded to `research/_*.md` (scratch; to be moved to `testbench/new_language_design/sources/`).
