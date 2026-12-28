# AIScript

> **Working title:** `AIScript` (taken from the workspace name — rename freely).
> **Status:** vision + research phase. Nothing is implemented yet; every code snippet below is a *sketch*, not a committed spec.

A programming language designed for **AI-authored code at scale**: a low-level module language for machine-speed work paired with a high-level flow language for architecture and orchestration — both compiled ahead of time into native machine code.

---

## 1. Why a new language

Classic languages were designed for humans to write. AI now writes most of the code, and the things that made those languages pleasant for people (ceremony, implicit conversions, macro magic, boilerplate) are exactly what breaks down when an LLM works across a large codebase:

- **Ceremony over intent.** Classes, headers, forward declarations, conversion constructors and builder boilerplate force an LLM to spend tokens on scaffolding instead of behaviour.
- **Syntax noise.** Rust's memory safety model is excellent, its syntax is not: lifetimes (`&'a mut T`), turbofish (`::<T>`), `impl Trait + Send + 'static`, `where` clauses, a marker-trait name for every concept. Naming is verbose and repetitive.
- **Conversion hell.** Two types with identical memory layout — e.g. `std::string` and a custom `String` class — still need conversion constructors and copy their own buffers. The layout is already shared; copying is a tax paid for type identity.
- **Source files are opaque text.** LLMs currently "read line-by-line", grep, and patch by hand. The compiler already knows the structure; it just doesn't expose it.

And the first AI-oriented experiments have promising pieces but aren't there yet:

| Source | Good concepts to harvest |
|---|---|
| [anomalyco/blood](https://github.com/anomalyco/blood) | fast recompilation, built-in testing |
| [anthropics/rattle](https://github.com/anthropics/rattle) | contracts for functions and AI agents |
| [shizoscript3](C:/Users/neu/source/repos/shizoscript3) (local) | high-level syntax for LLM-written apps, kernels, threading model, native-module ABI, strict type mode |

**Goal:** take those concepts (contracts, fast recompilation, easy testing, memory safety, typesafe high-level code) into one language with a clean, LLM-friendly syntax — and compile all of it into very fast native code.

---

## 2. The two-tier model

The language has **two tiers in one language**, because AI-authored programs have two kinds of code:

|  | Low-level tier | High-level tier |
|---|---|---|
| Name | **modules** (`.ai`? placeholder) | **flow scripts** (`.flow`? placeholder) |
| Purpose | fast primitives: buffers, math, parsers, codecs, kernels, hardware, OS glue | program flow, architecture, orchestration, I/O, config, state machines |
| Style | explicit types, explicit memory, borrow-checked, C-ABI friendly | shizoscript-like syntax, type-safe, low ceremony, concise |
| Speed | machine speed (AOT, SIMD, parallel loops) | must also compile to machine code — no VM, no interpreter |

Both tiers live in the same project, share one type system and one compiler; flow scripts call low-level module functions directly. The boundary is the incremental-compilation boundary: a module is compiled once and cached; flow code is cheap to recompile (and hot-reloadable in dev builds).

```
project/
  src/
    math/vec.ai          low-level module
    codec/png.ai
    app/main.flow        flow script: orchestration
  aiproject.toml         manifest
```

Symmetric idea: the AI writes the low-level pieces as **modules** and tests them; the high-level pieces are **program flow scripts** that use them. Human-readable, machine-verifiable.

### 2.1 What is explicitly *not* required

- No mandatory classes. Data is `struct` (layout) + top-level `fn` (behaviour) + `package`/module namespace. Classes only where identity or polymorphism genuinely helps.
- No inheritance hierarchy, no headers, no preprocessor (`#include`, macros), no conversion constructors.
- No whole-program monomorphisation surprises (research pending: how generics work — likely structural interfaces + specialization).

---

## 3. Syntax direction

Two syntaxes, one grammar core. Draft examples are sketches; the final grammar is a research deliverable.

Design rules for both tiers:

1. **C++-flavoured, borrowed without the noise.** Braces `{}`, `if (x) {}`, `for`, `while` — familiar to humans and predictable for LLMs. No Rust-style `<'a>`, `::<>`, `&mut`, `where`, `dyn`/`impl Trait`, `Option::Some(...)` unwrap dances.
2. **One canonical form.** The formatter is canonical; whitespace/indent choices are not semantic (except optional shizoscript-style indentation sugar). LLM edits never reformat unrelated code.
3. **Few keywords, all purposeful.** No `function`, `new`, `null`, `public`/`private`/`virtual` soup.
4. **Searchable, unique names.** Modules are namespaced (`vec.dot`), declarations are globally unique within their module; no gratuitous names like `Vec3::new_owned_checked`. Names are short, descriptive, stable.
5. **Tokens are regular.** No macros, no operator overloading beyond arithmetic/index convenience, no preprocessor magic; everything an LLM sees in source is what the compiler sees.
6. **Types are explicit at boundaries**, inferred locally inside function bodies. `let` optional; annotations on parameters and results are mandatory in modules and public flow functions.
7. **Zero-cost layout views instead of conversion types.** `string`/`bytes` are (length, ptr) views over a shared allocation; a `struct` with the same layout can be viewed/reinterpreted zero-copy (`view<T>`), never copied because a "class" differs. Ownership lives on the buffer, not on the viewing type.

### 3.1 Low-level module sketch

```css
package png.codec;

struct Chunk { kind: u32, len: u32, data: []u8 }

fn crc32(data: []u8) -> u32
    requires data.len > 0
    ensures  result >= 0
{
    ...low-level loop, unchecked where proven, SIMD kernel...
}

export fn decode(data: []u8) -> Image { ... }
```

*(Syntax here is deliberately sketch-level: `[]u8` vs `&[u8]`, contract spelling, etc. are open questions answered by the research phase.)*

### 3.2 High-level flow sketch

```css
flow render_report(input: Path, cfg: ReportConfig) -> !Report
{
    let bytes = file.read(input) ?? retry(3);
    let img   = png.codec.decode(bytes);
    let stats = img.pixels.par_map(pixel_brightness).sum();

    if (stats.mean < cfg.threshold)
        return Report.skip(stats);

    Report.ok(stats)
}
```

- shizoscript-inspired (`for` loops, `??` fallback, JSON-ish data, implicit scopes) but **statically typed**, no dynamic surprises.
- "without the fuck-ups": strict types by default, no implicit conversions, explicit nullability (`T?`), no truthiness on numbers, division-by-zero rules defined.
- Flow code still compiles to native code; what shizoscript does at runtime (bytecode, dynamic dispatch, GC) becomes static, lowered into the same IR as modules.

---

## 4. Memory model & borrow checking

Goal: memory safety of Rust, syntax not of Rust.

- **Ownership & borrowing**: unique owner, shared/unique borrows, move semantics, inferred regions instead of written lifetime annotations wherever possible. Borrow checker is compulsory for low-level modules.
- **No lifetime notation unless needed** (research: region inference, polonius-like, or explicit only at module boundaries). If a type carries a lifetime, it's written as a plain trait/constraint, not `<'a>`.
- **No null**: optional `T?`; `None`; non-null by default.
- **No dangling references**, no double free, no use-after-free; out-of-bounds is checked in debug/test (and at module boundaries), unchecked `unchecked{}` where the module can prove (or requires via a precondition).
- **Concurrency safety is part of the type system**: data-race-freedom derived structurally (a type is "shareable" if safe), no `Send`/`Sync` marker-trait alphabet soup.
- **High-level tier**: may use managed/ref-counted data (research: GC vs refs vs arena) for convenience; module tier manual/borrow-checked for speed. A value can cross the boundary as a view without copy.

### Open questions
- Does borrow checking hide completely behind inference, or does it need a minimal explicit annotation (e.g. `lend`/`owned`)?
- Can high-tier data be GC'd and module-tier borrowed from it without copies? (pinning/GC barrier research)
- What is the allocator interface? Explicit allocators in modules; runtime allocator for flow code.

---

## 5. Contracts (rattle-inspired)

**Contracts are a first-class part of every function** — not comments, not separate test files.

- **Syntax shape (tentative):** `requires <expr>`, `ensures <expr>` (with `result`), invariants on structs/types, optional contract cost.
- **They are visible to tooling**: an outline shows signature + contract, so an AI can read what a function promises without reading its body.
- **Enforced** in test/debug builds (runtime checks, exact expression), proven/checked statically where practical; erased in release unless configured.
- **Contracts are the specification** AI agents write code against — a "rattle"-style bridge between agent and implementation: the contract is the prompt, the validator, and the documentation in one.
- Contracts should cover: preconditions, postconditions, type/struct invariants, maybe loop invariants, effects (e.g. "allocs", "pure", "blocks"?) and error guarantees.
- Violation = runtime error/trap in tests, compile error where statically violated; tool surface reports contract coverage.

*(Research task: verify what rattle actually implements before committing to a contract syntax.)*

---

## 6. Testing & recompilation (blood-inspired)

- **Tests are language citizens**: inline `test` blocks beside the function (or a `tests/` folder), discovered automatically by the compiler/test runner.
- **Test runner built in**: `aisc test` compiles and runs; contracts act as automatic assertions in every test; property-test/fuzz hooks if cheap.
- **Fast recompilation**:
  - module-granular incremental compilation with cached artifacts (like blood; research exact mechanism);
  - a **compiler daemon** keeps state in memory for edit→compile→test in milliseconds; hot-reload of flow scripts for dev;
  - compile-time predictable: no macros/template explosion; single AST.
- **Agent edit loop**: replace function → typecheck changed function + contract, recompile only affected module, run targeted tests, report. Never a full clean build unless asked.

---

## 7. Source files & LLM-native tooling

Today's tool loop — grep, read whole files, write whole files — is wasteful and imprecise. Source files should be **parsed structures first, text second**.

**Rules for source layout, to make tools simple:**
- Declaration-oriented: every function/type/test is a top-level or module-level declaration with explicit end (braces, one canonical block).
- No preprocessor; no macros that generate declarations; no headers/duplicate declarations.
- A module = a file (or one folder with an index); manifest lists modules; imports are declared top-level.
- Byte-precise spans and stable symbol IDs maintained by the compiler; formatter is canonical so edits are local.

**LLM tool suite** (served by compiler/daemon, exposed as CLI + MCP/JSON-RPC):

| Tool | Returns |
|---|---|
| `outline(module)` | declarations: signatures, types, contracts — **no bodies** |
| `body(symbol)` | the exact implementation of one function |
| `types(module)` / `type(name)` | type definitions, layout, field offsets |
| `uses(symbol)` | every semantic reference (callers, reads/writes) with `file:span` |
| `replace(symbol, code)` | replace one whole function by name with new source; parse+typecheck; returns diagnostics or applied diff — the LLM never rewrites the rest of the file |
| `edit(span, code)` | precise range edit inside a function — rarely needed |
| `check()` / `diagnostics()` | errors with symbol + span, deduplicated, machine-readable IDs |
| `search(query)` | semantic symbol search (names, docs, contract clauses) — not text grep |
| `format()` | canonical format; applied after edits |

What this means for the AI: an overview of a codebase is a cheap outline call, not a file dump; a change is a named function replacement, not a full file rewrite (token saving and no accidental drift). Source "line-by-line reading" becomes the fallback, exact code fetch is the norm.

---

## 8. Concurrency & parallelism

Built into the language, not a library afterthought:

- **Threads** (`thread.spawn(...)`), **join/structured concurrency** (scopes; no fire-and-forget leaks), **mutex/lock guards**, **atomics**, **channels/queues**, **event**, **semaphore** — names and shapes from the shizoscript threading model where they were good, statically checked.
- **Data-race freedom** enforced by the type/ownership system (shared-read vs unique-write, derived shareability), so a `par` loop over a slice is checked rather than trusted.
- **Parallel loops / kernels**: `par_map` / `par_sum` / SIMD kernels (shizoscript kernels → native SIMD + worker lanes) — the common case (crunching buffers on all cores) needs no thread boilerplate.
- **Async** for I/O (a value of type `async T`/await) — design research pending; default flow is synchronous/simple, async is opt-in, and blocking calls must be visible.
- **No data races, no deadlocks by construction** where possible (locking discipline, structured tasks); blocking with held locks is a compile-time warning/error candidate.

---

## 9. C/C++ interoperability

The language must live next to existing native binaries and libraries:

- **C ABI is the wire**: exported functions/structs use C-compatible layout/ABI; internal layout is stable and documented by the compiler (`layout(Foo)`), so the same memory can be read/written by C/C++.
- **Calling existing C/C++ code**:
  - `extern "C" fn` declarations; link directives (`link("z")`, static/dynamic); bindgen-style **header import** (`import_c "libfoo/foo.h"`) so existing headers yield typed declarations automatically — no hand-written wrappers.
  - C++ interop (research: Swift/Carbon-style direct interop vs a shim): probably a thin C-ABI shim layer generated for classes/overloads, or direct `extern` with name mangling rules.
- **Being called from C/C++**: export a C ABI; embed runtime if flow scripts are used as a library.
- **No allocation mismatch**: explicit allocator parameter at boundaries; zero-copy views cross the ABI; strings are (ptr,len) views.
- FFI calls are checked for safety (e.g. `unsafe`-ish boundary marker or `extern` implies trust) — no wrapper classes like `std::string`/`custom String` converting each other.

---

## 10. Compilation pipeline & performance

- **Pipeline (tentative):** tokens → AST → semantic analysis (types + contracts) → ownership/borrow check → IR → native codegen (research: LLVM vs own backend/Cranelift) → LTO link.
- **Both tiers → same native IR**; flow scripts are not interpreted. No bytecode VM in release (optional debug VM/REPL).
- **Module-granular caching / incremental compilation** + compiler daemon (Section 6).
- **Performance targets:** C++/Rust-class output; zero-cost views; borrow-checked memory without GC pauses in modules; SIMD & parallel loops; deterministic compile times (no template/ macro explosion).
- **Runtime library** (small): allocator(s), thread scheduler, panics/contract violation handler, C ABI bridge. Flow tier may carry a small managed-runtime (refcount/GC) only when it asks for it.

---

## 11. Roadmap

| Phase | Deliverable |
|---|---|
| **R — research** (now) | prior-art notes: blood, rattle, shizoscript3, language landscape, tooling, concurrency/FFI → decisions in `research/` |
| **1 — spec** | grammar/BNF, type system notes, contract semantics, ownership model, tool protocol |
| **2 — prototype** | parser + AST + outline tool + minimal semantic checker; one codegen path for a hello-world flow calling a module |
| **3 — modules** | memory model + borrow check; C interop; incremental compile daemon + tests |
| **4 — flow tier** | high-level syntax, stdlib (file/IO/JSON/strings), concurrency, hot reload |
| **5 — hardening** | conformance suite, AI benchmark: an LLM builds/refactors a real project purely via the tool surface |

---

## 12. Open research questions

1. What exactly does **blood** do for fast recompilation and testing — which parts are language features vs tooling, and which mechanisms port over?
2. What exactly does **rattle** mean by "contracts for AI agents" — syntax, checking mode, agent workflow?
3. Which borrow-checking design gives Rust safety with a syntax LLMs won't choke on? (full inference, regions, arenas, or `lend` minimal annotations)
4. What does shizoscript's **kernels** module get right, and how does it lift into native language features?
5. Which codegen backend makes incremental compilation fastest and tooling integration easiest?
6. Does the high tier need GC/refcount/manual memory — and how do borrowed module values point into managed data safely?
7. What tool protocol (MCP? LSP? custom JSON) do LLMs adopt best for outline/body/replace operations?
8. How should concurrent data-race checking work syntactically (no `Send`/`Sync` trait zoo)?
9. How do C and C++ interop best map onto the type system?

---

## 13. Prior art & reading list

- [anomalyco/blood](https://github.com/anomalyco/blood) — fast recompilation, testing system
- [anthropics/rattle](https://github.com/anthropics/rattle) — contracts for functions and AI agents
- shizoscript3: `C:\Users\neu\source\repos\shizoscript3` (local) — high-level language for LLM-written apps; `docs/kernels.md`, `MAP.md`, `shizoscript_language_doc.md`
- Rust (memory safety, borrow checker), C++ (syntax, ABI), Zig, Odin, Mojo, Carbon, Swift, Go, Vale — research notes in `research/`.

---

*Research notes live in `research/` — see `research/README.md` for the index.*
