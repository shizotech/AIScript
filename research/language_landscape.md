# Language Landscape — Zig · Odin · Mojo · Carbon · Swift · Go · Vale

Survey for AIScript (Dec 2026). Facts below are taken from the official pages fetched
this run (see Sources); everything else is labelled **inference** or **unverified**.
No claim here comes from memory alone.

## 1. Zig

Official: <https://ziglang.org/documentation/master/> (language reference, fetched).

- **Syntax.** `fn name(x: T) -> U`, `export fn`, `extern fn`; error union return `!void`;
  `struct`, `enum`/`extern enum`/non-exhaustive enum, tagged/extern/bit-packed `union`,
  `opaque`; sentinel-terminated pointers/slices; `extern struct` / `bitpack struct` for
  C-ABI layout. Namespaces are `struct`/`enum`/`union`/`opaque` bodies (no `class`, no
  `package` keyword in the reference TOC).
- **Comptime as the generic mechanism.** Reference has a full comptime chapter: comptime
  parameters, comptime variables, comptime expressions, "Generic Data Structures"; `fn
  check(args: anytype) !void` infers parameter types at call time via `@TypeOf` /
  `@typeInfo`; `inline fn` and `inline` switch prongs. This is how duck-typed
  "interfaces" are built in practice — `std.mem.Allocator`-style vtable structs passed as
  `anytype` / comptime type params (**inference** from `anytype` + `@typeInfo` +
  comptime generics in the reference).
- **Memory / ownership.** No borrow checker and no lifetime syntax in the type system.
  The reference has a "Lifetime and Ownership" chapter under "Choosing an Allocator";
  ownership is manual, allocation goes through an explicit `Allocator` value (heap
  allocation failure is modelled as error/optional). `defer` / `errdefer` order cleanup;
  `std.testing.allocator` reports leaked allocations in tests (excerpt verified).
- **Errors.** Error sets + error unions (`!T`), `catch`, `try`, `errdefer`, inferred error
  sets, error return traces. Errors are values, not exceptions.
- **Lesson for AIScript.** Comptime generics + `anytype` is the cheapest way to get
  structural duck-typing with zero runtime cost and a clean syntax; allocator-as-parameter
  is the proven template for explicit memory without a GC. Cost: comptime-heavy APIs
  hurt tooling/outline clarity, so AIScript should expose typed structural interfaces
  rather than "magic comptime" in public signatures.

## 2. Odin

Official: <https://odin-lang.org/docs/overview/> ("Introduction", fetched).

- **Syntax.** Procedures (`proc`), procedure types and calling conventions; `struct` with
  `struct` directives and `#all_or_none`; `using` (statement and struct-field lifting),
  `when` conditional compilation, `defer`; `or_return` / `or_else` / `or_break`
  operators for option/error plumbing; enumerated arrays, bit sets, bit fields, SIMD
  vector types, `[dynamic; N]T`, SOA pointers (`soa_zip`); fixed-capacity dynamic arrays.
- **Polymorphism.** "Parametric polymorphism" and "Subtype polymorphism" both listed in
  the overview TOC; the language is built around explicit parametric polymorphism
  instead of a class hierarchy. Generics here are monomorphised per concrete parameter
  (**inference** from parametric polymorphism wording).
- **Memory / ownership.** Allocator-centric: "Allocators", "Tracking allocator",
  "Implicit context system", "Explicit context definition", plus a "Bedrock mode".
  No borrow checker / lifetime annotations appear in the overview. Safety is manual,
  with tracking-allocator leak reporting as the main guard (**inference**).
- **C interop.** Dedicated "Foreign system": `foreign import` / `foreign` blocks, C
  variadic procedures, inline assembly, vendor-library binding. Strings are `(ptr, len)`
  while `cstring` is NUL-terminated — interoperability is a distinct type, not a
  conversion class.
- **Parallelism.** `#parallel` / parallel `for` is **not** mentioned in the fetched
  overview (the overview only shows loop-unrolling directives). Treat the attribute as
  **unverified**; SIMD vectors and SOA pointers are verified.
- **Lesson.** Odin's implicit context allocator is the ergonomic answer for the high
  tier (ambient allocator, overridable per scope), while explicit context fits modules.

## 3. Mojo

Official docs: <https://mojolang.org/docs/>, Manual: <https://mojolang.org/docs/manual/>
and <https://mojolang.org/docs/manual/quickstart/>. Source:
<https://raw.githubusercontent.com/modularml/mojo/main/README.md>.

- **Status (verified Dec 2026).** The Modular Platform repo (MAX + Mojo) is open-source;
  its README states the **Mojo compiler source is available since August 2026** (with
  the Mojo stdlib and MAX components). Mojo is no longer closed-source-only; docs live at
  mojolang.org. `mojolang/mojo` returned 404 — the official repo is `modularml/mojo`.
- **Syntax.** Python-derived with static types: `def calculate_average(temps:
  List[Float64]) raises -> Float64:`, `var total = 0.0`, `raise Error(...)`, indentation
  blocks, `[:]`-free generics use `[...]` type arguments. Python devs are an explicit
  docs audience ("Tips for Python devs").
- **Ownership (verified structure, spelling partly inferred).** Manual TOC chapters:
  "Structs", "Ownership" → "Value ownership", "Introduction to ownership", "Lifetimes,
  origins, and references", "Value lifecycle", "Automatic value destruction",
  "Requiring explicit destruction", "When values become initialized", "Register and
  trivial types". So ownership is a first-class value-level concept with explicit
  annotations (`owned` / `borrowed` / `inout`, `ref [origin]` — **inference** for exact
  spellings; the TOC confirms value ownership, origins/references, and explicit
  destruction).
- **Effects.** `raises` is an explicit function-effect annotation on the return arrow;
  errors are raised with `raise` (verified in the quickstart). Other effects (`async`,
  `captures`, `inout`) were not read in this fragment: **unverified**.
- **Other mechanisms.** Structs, traits, GPU programming and SIMD-oriented "tour" are in
  the docs index; `parallelize`/`SIMD` syntax is **unverified** here (not printed in the
  fetched excerpts). Struct layout control exists (register/trivial types in TOC).
- **Lesson.** Mojo proves a Python-flavoured, indentation-based syntax can carry real
  ownership annotations and explicit effects; for AIScript the takeaway is the
  *annotation vocabulary* (owned/borrowed/inout, origins, raises) and the explicit
  destruction hook, not the Python syntax (AIScript wants braces + C++ flavour).

## 4. Carbon

Official: <https://raw.githubusercontent.com/carbon-language/carbon-lang/trunk/README.md>.

- **Status (verified Dec 2026).** README calls Carbon "an experimental successor to
  C++" and states plainly it is **"not ready for use"** in the project-status section.
  Detailed 2024/2025 toolchain progress: **unverified** (not fetched).
- **Goals (verified).** "Performance matching C++ using LLVM, with low-level access to
  bits and addresses"; "interoperate with your existing C++ code, from inheritance to
  templates". Interop-first and C++-compatible by design; it is the closest analogue to
  AIScript's §9 requirement.
- **Type system model.** Generics with a class/interface split (`class` for concrete
  types, `interface` for abstract constraints, `interface` only for facet types) is the
  documented Carbon design — **inference/unverified** for this run (README excerpt did
  not contain the type-model details). Treat Carbon as a design reference for
  interop/genetics, not as shipped code.
- **Lesson.** If AIScript wants direct C++ interop (inheritance, templates, overloads,
  member functions, class templates), Carbon's approach is the only surveyed language
  aiming for full C++ *source* compatibility rather than a C-ABI shim; but its status
  means AIScript should copy the goal and validation of interop, not depend on Carbon
  tooling.

## 5. Swift

Official: Swift Book ARC chapter
<https://raw.githubusercontent.com/swiftlang/swift-book/main/TSPL.docc/LanguageGuide/AutomaticReferenceCounting.md>,
C++ interop <https://www.swift.org/documentation/cxx-interop/>,
proposals index <https://api.github.com/repos/swiftlang/swift-evolution/contents/proposals>.

- **Value vs reference (verified).** ARC "reference counting applies only to instances of
  classes"; structures and enumerations are value types "not stored and passed by
  reference". Value types are copied on assignment; classes carry automatic
  reference-counted lifetime. This gives a clean two-kinds-of-data story without a GC.
- **Ownership annotations (verified titles, modifiers inferred).** Accepted proposals
  include SE-0377 *parameter ownership modifiers* (the `borrowing` / `consuming`
  modifiers — **inference** for the exact keywords), SE-0390 *noncopyable structs and
  enums* (move-only / affine types = `~Copyable` types), SE-0427 noncopyable generics,
  SE-0429 partial consumption, SE-0432 noncopyable switch, SE-0507 borrow accessors,
  SE-0519 borrow/inout types, SE-0562 subscript ownership parameters. So Swift has
  shipped both explicit ownership modifiers and move-only (non-copyable) types, with
  borrowing machinery continuing to mature.
- **C++ interop (verified).** The official guide "Mixing Swift and C++" covers: enabling
  C++ interoperability, importing C++ via Clang modules, **C++ classes/structs mapped
  as Swift value types by default**, constructors, data members, member functions
  (const vs mutating), overloads, virtual and static functions, class templates, C++
  containers, conforming C++ types to Swift protocols, and source stability guarantees.
  This is the most complete shipped C++-in-Swift interop in the survey.
- **Lesson.** Swift's explicit-but-optional ownership modifiers are exactly the
  "annotations only at boundaries" pattern AIScript wants: inference inside bodies,
  explicit `borrowing`/`consuming` when crossing API boundaries, plus affine
  noncopyable types for handles and locks. Swift's ARC-on-classes / value-on-structs
  split is a realistic blueprint for the high tier, provided borrowed module views into
  managed heap are pinned/barriered.

## 6. Go (brief)

Official: <https://go.dev/doc/effective_go>.

- **Simplicity + GC (verified).** Garbage collector + channels; "a goroutine has a
  simple model", goroutines communicate via channels; "only one goroutine has access to
  the value at any given time. Data races cannot occur, by design" (the CSP slogan).
  No manual memory syntax, no ownership annotations.
- **Structural interfaces (verified by example).** `fmt.Fprint` takes "any object that
  implements the `io.Writer` interface"; types satisfy interfaces implicitly by method
  set — no `implements` declaration. (Effective Go predates generics; generics are
  noted as newer than the doc.)
- **Lesson.** Structural interfaces + GC is the low-ceremony ceiling for the flow tier;
  its weakness is exactly AIScript's module tier (no layout control, no borrow checks,
  races prevented only by convention).

## 7. Vale / Valen (+ Hylo note)

Official: <https://raw.githubusercontent.com/ValeLang/Vale/master/README.md>,
<https://raw.githubusercontent.com/valen-lang/valen/main/README.md>.

- **Vale status (verified).** The ValeLang/Vale README now opens with: "**Vale is
  archived and no longer being worked on**", spirit and code live on in the **Valen**
  programming language. Vale used LLVM, static typing, **generational references** for
  memory safety, single ownership without GC or a borrow checker, and "**will soon have
  region borrow checking**". That promise never shipped as a stable product; the repo is
  research-stage/archived (0.x, no 1.0).
- **Valen (verified).** successor repo: AOT to LLVM; "still a prototype and barely past
  the proof-of-concept stage"; plans a usable 0.1 after stabilisation; Rust interop
  ("able to call into existing Rust libraries"); memory-safety and data-race-safety via
  "a new ..." mechanism (README text cut at "gro" in the fetch → mechanism name
  **unverified**). So "memory safety without lifetime annotations" is still a research
  claim, not shipped tech.
- **Hylo (verified from repo README).** hylo-lang/hylo is explicitly marked "**Outdated
  Implementation of Hylo**"; current compiler is hylo-lang/hylo-new. Hylo is described
  as "leverages **mutable value semantics** and generic programming for high-level
  systems programming". Lifetime-free guarantees are **unverified** in this fetch.

## Comparison table

| Language | Syntax family | Memory model | Borrow checker / lifetimes | Safety mechanism | Interfaces | Status (Dec 2026) |
|---|---|---|---|---|---|---|
| **Zig** | C-like, braces, `fn` | Manual, `Allocator` value, `defer`/`errdefer` | No borrow checker, no lifetime syntax | Error-unions, comptime, testing-allocator leak reports | Comptime duck typing (`anytype`, `@typeInfo`), vtable structs (inference) | Stable, widely used |
| **Odin** | C-like, `proc`, braces | Manual + context/implicit allocators, tracking allocator | No borrow checker in overview | Foreign system, parametric polymorphism, `when` | Parametric + subtype polymorphism (TOC) | Active; `#parallel` unverified |
| **Mojo** | Python-like, indentation, static types | Value-level ownership, origins/references, explicit destruction | Origins model (value ownership chapter) | `raises` effect, `owned`/`borrowed`/`inout` (spelling inferred) | Structs + traits (docs index) | **Open-source compiler since Aug 2026** |
| **Carbon** | C++-flavoured | C++ memory, interop-first | Not a borrow-checker language | C++ interop (inheritance→templates), LLVM perf goal | Generics/interface model (unverified here) | **Experimental, "not ready for use"** |
| **Swift** | Swift (C-like braces) | ARC classes + value structs/enums | Ownership modifiers + noncopyable (move-only) proposals | ARC, `borrowing`/`consuming` (inferred), `~Copyable` (inferred) | Protocols; structural-ish | Shipped; C++ interop mature (Swift 6.4.x page) |
| **Go** | C-like, minimal | GC, goroutines/channels | None | GC + CSP ("races cannot occur, by design") | Structural (implicit method sets) | Stable |
| **Vale → Valen** | Vale: C-like with generics | Generational refs, single ownership, no GC | Planned region borrow checking (not shipped) | Generational references, Fearless FFI | (not inspected) | **Vale archived; Valen prototype** |
| **Hylo** | (not inspected) | Mutable value semantics + generics | Claim unverified | Research implementation (hylo-new) | Generic programming | Research / moved repo |

## Concrete recommendations for AIScript

**A. Syntax direction (C++-flavoured, LLM-clean).**

1. **Keep braces, `fn`, explicit types at boundaries; take Zig/Odin's low-noise type
   inventory** (`T?`, `[]u8`/slices, error union `!T` or `fails { E }` from Blood) —
   all three surveyed low-level languages converge on `(ptr, len)` slices and
   `struct`/`enum`/`union` as the core vocabulary, with no class requirement.
2. **Adopt dot paths + no `::` / turbofish.** Blood already does module dot paths
   (`png.codec.decode`); Zig/Odin/Carbon generics use `Vec<u8>` type arguments without
   `::<>`. Keep `<T>` only on type names, never on call sites unless inference fails.
3. **Reuse Mojo/Swift's ownership vocabulary minimally at boundaries**: a parameter
   modifier (`move x: T`, `mut x: T`, `borrow x: T`) on the parameter rather than
   `&'a mut` sigils, matching Blood's `x: T`/`mut x: T`/`move x: T`. Inside bodies,
   infer origins/loans.
4. **Effects as annotations, not keywords:** Mojo's `raises` on the return arrow and
   Blood's `fails { E }`/`needs { S }` are the same idea; keep errors in the type and
   `raises`/`async` as opt-in effect rows. This is visible in signatures, which the
   outline tool (§7 of README) can expose cheaply.
5. **No macros/templates** (Zig comptime is powerful but opaque to an outline; Swift/
   Carbon C++ templates are compile-time expensive). Prefer structural interfaces with
   declared signatures + compiler-generated witnesses; use comptime-like
   specialization only internally.

**B. Memory model.**

6. **Two-tier ownership, one checker.** Modules: manual/borrow-checked with explicit
   allocators (Zig's `Allocator` value, Odin explicit context). Flow: Odin-style implicit
   context allocator or Swift-style ARC boxes (Swift ARC only covers class instances;
   structs are values → map flow objects to ref-counted boxes + value structs). A value
   crossing tiers is an owner+view pair, never a "conversion constructor".
7. **Ownership on buffers, views on top (zero-copy layouts).** Blood's Owner/View/Holder
   split + Swift C++-interop "C++ classes are value types by default" is the model:
   `view<T>` carries `(ptr, len, layout-proof)`; reinterpreting a struct with equal
   layout (Carbon/Swift style layout equivalence) is a compile-time checked cast, not a
   copy. Views are borrows; they keep the owner alive (Blood holder rule) and block
   overlapping writes.
8. **Move-only (affine) types for locks/resources.** Swift's SE-0390 noncopyable
   structs/enums (plus SE-0427/0429/0432 partial-consumption support) and Blood's
   `linear struct`/`Shared<T>` demonstrate the minimal annotation: one `move`/`linear`
   marker on a type, consumed-once check, `defer`/`errdefer` for release. No lifetime
   annotations are needed for this.
9. **No GC in modules; optional managed runtime in flow.** Go proves GC + structural
   interfaces is ergonomic but gives no borrow guarantees; Swift proves ARC is
   fine-grained but needs care at borrow boundaries (pinning/barrier). Recommend:
   arena/refcount pool owned by flow code, exposing `view` to modules with a pin
   barrier; derive shareability structurally from ownership/layout (a type is shareable
   iff all subfields are), avoiding Swift `Sendable`/Rust `Send` marker traits.
10. **Data-race safety by construction, not library.** Adopt Odin "Tracking allocator"
    idea for debug ownership checks and Go's CSP for flow channels, but check `par`
    loops with the same borrow checker (unique write XOR many shared reads); do not rely
    on `#parallel` Odin semantics (unverified).
11. **Allocator is a parameter at FFI boundaries.** Zig/Odin make the allocator explicit
    in signatures → no malloc/free mismatch; expose `alloc: Allocator` in module
    functions and thread it through C-ABI calls, which also satisfies README §9.

**C. Interfaces vs nominal types.**

12. **Structural interfaces for flow, witness-based generics for modules.** Go's
    implicit method sets + Zig's comptime duck typing show that structural satisfaction
    is both LLM-friendly (no `implements` boilerplate) and zero-cost when witnesses are
    generated. Use nominal `trait`/`interface` declarations only to name a constraint
    for tooling and contracts; keep `class` out except identity-bearing objects.
13. **Contracts/effects visible in outline.** Mojo's docs structure and Blood's
    `needs/provide` show ambient capabilities (allocator, IO, FFI trust) are the same
    mechanism as the flow/module boundary; expose them in the outline so the AI sees
    `fn decode(data: []u8) -> Image raises` without a body read.

**D. Status-risk notes for planning.**

14. **Treat zero-annotation region inference as an experiment.** Vale's "region borrow
    checking" stayed "soon" and the repo is now archived (Valen is pre-0.1). AIScript's
    borrow checker should ship with inference-first plus a small explicit escape hatch
    (`lend`/`owned`/`move`), not depend on full region inference in v1.
15. **Carbon is design input, not a dependency** (not ready for use). Swift's shipped
    ownership/noncopyable + C++ interop proposals and Zig's allocator/comptime are the
    practical references to copy; Mojo (open-sourced Aug 2026) is now readable source
    for an effects+ownership implementation.

## Sources (all fetched this run; Dec 2026)

- <https://ziglang.org/documentation/master/> — Zig language reference (excerpted).
- <https://odin-lang.org/docs/overview/> — Odin overview intro.
- <https://mojolang.org/docs/>, <https://mojolang.org/docs/manual/>,
  <https://mojolang.org/docs/manual/quickstart/> — Mojo docs TOC + quickstart fragment.
- <https://raw.githubusercontent.com/modularml/mojo/main/README.md> — Modular/Mojo
  open-source status ("Mojo compiler … since August 2026").
- <https://raw.githubusercontent.com/carbon-language/carbon-lang/trunk/README.md> —
  Carbon project status/goals.
- <https://raw.githubusercontent.com/swiftlang/swift-book/main/TSPL.docc/LanguageGuide/AutomaticReferenceCounting.md>
  — ARC chapter.
- <https://www.swift.org/documentation/cxx-interop/> — "Mixing Swift and C++" TOC.
- <https://api.github.com/repos/swiftlang/swift-evolution/contents/proposals> — accepted
  proposal filenames (ownership, noncopyable, interop).
- <https://go.dev/doc/effective_go> — Go concurrency/interfaces.
- <https://raw.githubusercontent.com/ValeLang/Vale/master/README.md> — Vale archived notice.
- <https://raw.githubusercontent.com/valen-lang/valen/main/README.md> — Valen prototype.
- <https://raw.githubusercontent.com/hylo-lang/hylo/main/README.md> — Hylo outdated impl.

## Confidence & unverified

- **High:** Zig comptime/errors/allocators; Odin overview feature list; Mojo
  open-source status + docs ownership chapters + `raises`; Carbon "not ready for use" +
  C++ interop goals; Swift ARC value/class split, noncopyable proposals, C++ interop
  page; Go GC/CSP/structural interface; Vale archived + Valen prototype.
- **Medium (inference):** exact Mojo spellings `owned`/`borrowed`/`inout`; Swift
  `borrowing`/`consuming`/`~Copyable` spellings; Zig "interfaces via comptime" idiom;
  Odin parametric monomorphisation and context-allocator ergonomics.
- **Unverified:** Odin `#parallel` / parallel for; Odin no-borrow-checker statement (from
  TOC absence); Mojo `parallelize`/SIMD details, `async`/`captures` effects; Carbon
  generics/class/interface details and 2024/25 progress; Vale "region borrow checking"
  shipping state beyond "will soon"; Valen's safety mechanism name (README truncated);
  Hylo lifetime-free claims.
