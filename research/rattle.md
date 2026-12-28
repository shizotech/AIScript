# Rattle — research report

Date: 2026-12-28. Repository: `anthropics/rattle` @ `main`. Metadata from the GitHub API: created and pushed 2026-12-17, 34,078 stars, 151,161 KB, Apache-2.0, description null. I fetched metadata, root listings and selected raw files into `testbench/rattle/`; I did not build or run the toolchain.

## 1. What it is and status

- **What it is.** Rattle is a *Rust-like, dependently typed language and verified compiler toolchain*, paired with **AnTT**, the dependent type/proof assistant in which contracts and proofs are written, and a formal x86 processor/Linux model in Lean and AnTT. It is not a small Rust library or an agent framework. It is a research programming-language ecosystem: the repository root holds `antt/`, `rattle/`, `x86-model/` and `skills/`. See [root README](https://github.com/anthropics/rattle/blob/main/README.md#L16-L23) and [root API listing](https://api.github.com/repos/anthropics/rattle/contents).
- **Status.** The README starts with **"Research preview. Not maintained and not accepting contributions."** and warns it is **"not security audited"** for deployment/untrusted code. [README](https://github.com/anthropics/rattle/blob/main/README.md#L1-L6)
- **Implementation scale.** This is substantial code, not a sketch. A partial tree snapshot (about 50k entries; fetch cut off partway through `rattle/compiler/proving`) lists 42,927 blobs: 24,030 under `antt/` and 18,892 under `rattle/`, with 33,285 `.antt`, 3,785 `.rt`, 1,682 `.rs` and 287 `.md` paths. These are lower bounds, not complete counts. The README also links demos: verified compiler (`rattle/examples/exprc`), verified zlib, verified ray tracer, Mathlib translated into AnTT, and 1.4 GB checked proof terms. [README](https://github.com/anthropics/rattle/blob/main/README.md#L42-L66)
- **Platform/build cost.** The compiler supports x86-64 Linux only, needs an x86-64 Linux/AVX2 machine with 16 GiB RAM, Bazelisk, and 4–6 hours / 32 GiB to bootstrap from source. This is a heavy research toolchain, not a lightweight library. [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L23-L31)

## 2. Contract model and syntax

Contracts are source-level declarations, written in AnTT propositions, attached directly to signatures/types. They apply to `requires` preconditions and `ensures` postconditions; attributes encode panic, termination and IO behaviour. [GUIDE: Contracts](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L50-L108)

- **Clause text.** "The text within a clause's braces is an AnTT proposition, and it never runs." Arguments are in scope by parameter name; `ensures` names the return value `result`; `specs` is the crate's own AnTT specification library (`specs/`); `types` and constants come from compiler-generated definitions; a prelude and `ghost { from .. use .. };` imports are available. Values are mathematical: `u8` is a natural number, `Vec` is a list. Notation includes `≡`, `×`, `⊎`, `→`. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L63-L71)
- **Quoted example (postcondition and `result`).** From the guide's `max`:

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

- **Quoted example (precondition + postcondition), from README's `Vec::at`:**

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

  `x.now` denotes the referenced value. For `&mut`, `x.old` is the value before the call and `x.new` is the value when the borrow ends. [README](https://github.com/anthropics/rattle/blob/main/README.md#L26-L36), [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L99-L104)
- **Mutation example.** `ensures { self.new ≡ self.old ++ [ value ] }` expresses that `push` appends `value` once to the old vector. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L101-L104)
- **Named clauses and local proof facts.** The agent skill shows named postconditions, e.g. `ensures hit { ... }` and `ensures miss { ... }` on `find`. Separately, `prove! { left + right < 256 };` adds a local fact for later goals; it "never runs and isn't part of the function's contract". [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L56-L59), [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L171-L179)
- **Clauses and attributes** ([GUIDE table](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L86-L97)):
  - **No contract:** no undefined behaviour and no IO except through arguments or a static, *but it may panic or never return*.
  - **`requires { P }`:** each verified caller must prove `P`; **"Nothing checks it at run time."**
  - **`ensures { Q }`:** `Q` holds if the function returns.
  - **`#[never_panics]`:** the function does not panic.
  - **`#[total]`:** no panic, and terminates if no thread is starved; "A system call may block, so total code does no IO."
  - **`#[unconfined]`:** may exit and do any IO, e.g. `println!`.
  - Crate defaults via `#![total]` / `#![never_panics]`, with `#[partial]` opt-out; crates in the Rust dialect generally default to `#[unconfined]`. A `main` using `println!` "can't be total or have an `ensures`". [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L90-L97)
- **Type invariants and models.** Types can carry ghost invariants and a mathematical `Model`. Quoted from the guide:

```rattle
#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}
impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}
```

  `new()` must establish `ensures { result ≡ 0 }`. Invariants are facts verified code keeps true for every value of a type; models stand for values in contracts. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L110-L134)
- **Loops and measures.** Loop invariants and termination measures live in separate proof files (`proofs/Invariants.antt`), not in the function contract; the skill's details cover labels (`'scan: while` → field `scan`) and measures for total loops. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L181-L183), [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L158-L167)
- **Effects and limits.** Contracts can describe IO, locks and cancellation ([GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L106-L108)). Rattle's own open-questions list says contracts can specify system calls, panic and non-termination, "but each statement has its own mechanism"; unifying these via an effect system is an open question. Contracts do not rule out stack exhaustion; only a special limit rules out heap exhaustion; generic contracts assume trait methods behave. Proving termination is possible, but liveness/constant-time and FFI composition are open. [README](https://github.com/anthropics/rattle/blob/main/README.md#L79-L90)

## 3. Enforcement mechanics

- **What is checked, and when.** Verification is a **static proof obligation at build/compile time over MIR**, not runtime checking and not a test harness. Rattle's MIR has defined formal semantics; the compiler lifts function contracts into obligations over MIR. [README](https://github.com/anthropics/rattle/blob/main/README.md#L38)
- **Who discharges obligations.** The compiler turns each function into proof obligations, "discharges the routine ones from the borrow checker, and leaves the rest to a tactic or handwritten proof". Proofs live per crate in `specs/` and `proofs/`; open goals are emitted with the known facts. [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L1-L10), [GUIDE: Proofs](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L145-L183)
- **Proof artifact shape.** `needs.max-needs` is a generated record of goals; a proof is a value of it, built with `known`, branch `elim`, tactics such as `grind_qf`, and `?` as a placeholder. A default tactic can live in `proofs/Lib.antt`; axioms are off by default and must be declared in Bazel (`rattle_library(... axioms = [...])`), propagated to dependents and disclosed by the verifier. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L149-L193)
- **Backend.** Proofs are about MIR; the verified backend carries them to x86/Linux executables, but "the front end, which lowers source to MIR, is proven memory safe apart from its calls into AnTT, but we trust it to be correct." Bootstrapping trusts Rust/AnTT in stages; the final compiled `rattle` executable "is not verified" because it links AnTT/musl. [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L5-L21)
- **Violation behaviour.** In a verified build an unproved obligation means a build failure/open goal (the skill says done only when `bazel build` exits 0; `.dev` targets print goals but "give no verdict"). There is no dynamic trap/exception for a violated `requires`/`ensures`; clauses "never run" and `requires` is never checked at run time. A dynamic violation is ruled out only if the proof is sound. [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L13-L24), [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L63)
- **Fast/unproved mode.** `rattle build --unproved` "skips all proofs"; "Rattle makes no guarantees for these builds, and even safe code can corrupt memory." Tests run unverified programs in a sandbox (the test suite is large and slow). [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L40-L42), [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L64-L70)
- **Trust boundaries.** Even a verified build assumes the x86/Linux model matches reality and machine assumptions (no hardware/kernel bugs, no debugger, no `/proc` memory writes); proofs allow stack overflow at any call. Known holes and trusted bases are explicit in the threat model. [README](https://github.com/anthropics/rattle/blob/main/README.md#L68-L77), [THREAT_MODEL](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)

## 4. Contracts + AI agents

- **Motivation.** README explicitly frames Rattle as enabling LLM-written code: with increasing model intelligence, smarter models "can assist with mechanizing the proofs", and formal verification is called critical "when LLMs write most code". [README](https://github.com/anthropics/rattle/blob/main/README.md#L14)
- **Agent integration is skills + repo instructions, not an agent protocol.** README tells an AI model to take `skills/` as **Agent Skills** format; `AGENTS.md` (imported by `CLAUDE.md`) tells an agent to read `skills/rattle/SKILL.md` and `skills/antt/SKILL.md` before writing any Rattle/AnTT, and warns the compiler may take hours to build. [README](https://github.com/anthropics/rattle/blob/main/README.md#L65), [AGENTS.md](https://github.com/anthropics/rattle/blob/main/AGENTS.md), [SKILL.md](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md)
- **The agent loop is literally specified in the skill:**
  1. "Write the spec, the code and its contracts. Put the default tactic's line in `proofs/Lib.antt`."
  2. From the module root run `bazel run //PACKAGE:NAME.dev`, optionally `-- --only PREFIX`; "A small crate takes seconds, so run it after each edit."
  3. "The output names each open goal, the facts that it may use, and the text to paste. Never guess a name: copy it." For long output, filter with `grep -E '^error|^    goal'`.
  4. Give loops invariants first; then inspect leftover goals. If a goal is true, add a lemma to the tactic's rule set or answer it; if false, strengthen an invariant or callee `ensures` — "a caller never sees a body".
  5. Done when `bazel build` exits 0; `.dev` gives no verdict; tests use `NAME.tests.dev`; expect twenty runs or more.
  6. Hard rule: "Never get a pass by weakening a contract, strengthening a `requires`, or adding `proved = False`, `unproved` or `axioms`, unless you were asked to. If a claim can't be proved, say which goal is open and why." [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L13-L24)
- **What "contracts for AI agents" means here.** It is an *executable formal specification* layer + a proof-checker feedback loop for an LLM: the contract is both what the agent must prove and what the next agent reads (callers reason from `ensures` without reading the body). The "prompt" is an AnTT proposition in a `specs/` library, not natural-language text; the verification oracle is the compiler's printed proof goals/tactics. No MCP, LSP or JSON agent protocol is described in the files reviewed; the protocol is filesystem skills plus CLI output. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L50-L70), [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L13-L24)
- **Agent-friendly ergonomics.** Goals are named (`f-GOAL`), facts are printed as `known.STEP.FIELD`, generated modules are documented, `?` asks the build to print needed facts, unknown fields list valid ones, and the default tactic auto-tries unproven goals. This is useful "pit of success" machinery for an AI loop. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L145-L179), [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L169-L185)

## 5. What AIScript should adopt / avoid

Context: AIScript README §5 wants contracts first-class, visible to tooling, enforced in test/debug and erased in release; §12 Q2 asks what Rattle actually means. [AIScript README](../README.md)

**Adopt**

1. **One source of truth per function.** Put `requires`/`ensures` (and effect attributes) directly on signatures/types, expose them in outlines, docs and agent tools, and name clauses. Support `result`, named clause labels and reference projections (`now`, `old`, `new`) so mutation is expressible without English. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L50-L108)
2. **Separate spec vocabulary from code.** In Rattle a contract is a pure AnTT proposition over mathematical values and cannot call Rattle functions; crates keep `specs/` definitions separately. AIScript should have a small pure spec language/namespace (ghost functions, math types), not executable implementation calls, so contracts cannot be circular and callers can rely on them without reading bodies. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L63-L84)
3. **Obligation architecture at IR, not AST.** Generate proof obligations from typed/MIR-level semantics; auto-discharge routine type/borrow/bounds facts first, then leave explicit named residual goals. This is what makes verified `at` a no-bounds-check accessor, and keeps backend proofs coherent. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L99-L104), [README](https://github.com/anthropics/rattle/blob/main/README.md#L38)
4. **An explicit agent skill + machine-readable goal loop.** Copy the *shape* of `skills/rattle/SKILL.md`: a loop (write contract/code → run check → read printed goals/facts/names → close or strengthen → exit 0), temporary partial goals, "never weaken contract" rule, and "report open goal + why". Make tool output expose goal IDs, assumptions and paste-ready terms. [SKILL](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md#L13-L24)
5. **Explicit effect attributes and honest verdicts.** Adopt `#[never_panics]`/`#[total]`/`#[unconfined]`-style declarations plus crate defaults and opt-outs, but unify effects as Rattle's own open question recommends. Keep "no verdict" development mode distinct from accepted/verified builds. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L90-L97), [README](https://github.com/anthropics/rattle/blob/main/README.md#L81)
6. **Threat model and guarantee labels.** Publish trusted base, assumptions, axioms, known holes and what "verified" does *not* cover (stack/heap abort, FFI axioms, machine model). Label unproved/release modes so agents cannot mistake a fast build for a verified one. [THREAT_MODEL](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md), [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L23-L27)

**Avoid (or adapt carefully)**

7. **Do not make a full dependently typed proof assistant the only contract language.** Rattle's open questions explicitly call out contract legibility for readers unfamiliar with AnTT. Start AIScript with a small first-order/refinement expression surface; escalate to proofs/quantifiers only when needed. [README](https://github.com/anthropics/rattle/blob/main/README.md#L79-L84)
8. **Do not discard runtime checks for proof-only enforcement.** Rattle's `requires` is never checked at run time, proofs are all-or-nothing (`bazel build` exit 0), and `--unproved` can corrupt memory. AIScript §5's test/debug runtime enforcement and erased release is a different, complementary model; keep it, with static checks where practical. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L90-L92), [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L40-L42)
9. **Do not copy the platform/toolchain/bootstrap assumptions.** x86-64 Linux only, Bazelisk monorepo, 4–6 h bootstrap, 16–32 GiB RAM and 10–100 GB disk are research constraints. Prefer portable, incremental AIScript tooling and a lightweight self-contained checker. [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L25-L31)
10. **Do not copy the IO/effect escape hatch unchanged.** `#[unconfined]` makes `main` with `println!` unable to be `#[total]` or carry `ensures`; AIScript should let `main` have contracts/declared IO effects. Also avoid making every call prove its precondition with no dynamic fallback for complex, high-level code. [GUIDE](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md#L94-L97)
11. **Do not treat Rattle as a dependency or production-grade oracle.** It is a research preview, "not maintained and not accepting contributions", "not security audited", frontend trusted, backend/bootstrapping trusted via AnTT/Rust; borrow mechanisms and contracts, don't vendor unverified claims. [README](https://github.com/anthropics/rattle/blob/main/README.md#L1-L14), [rattle/README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#L17-L27)

## 6. Gaps and unverified items

- **Not independently verified:** I did not bootstrap/build Rattle, reproduce the zlib/ray-tracer/exprc demos, count complete tests (tree download timed out), or audit the proof checker; all large-repo/demo statements are documentation claims plus lower-bound file counts.
- **Repo is very new (created 2026-12-17) and actively research-marked**; API metadata has `description: null`. Status could change quickly; re-check before relying on paths/commands.
- **No documented agent protocol beyond skills/CLI** was found in the files reviewed; there may be other tooling in `rattle/tools/` or `tools/` not examined. "Agent workflow" claims are therefore scoped to `README`, `AGENTS.md`, and `skills/rattle/SKILL.md`.
- **Open design gaps stated by Rattle itself:** unified effects, contract legibility/pit-of-success, stack/heap bounds and abort freedom, liveness/constant-time, FFI composition, multi-target support, distributed verification, incremental adoption from other ecosystems, packaging. [README](https://github.com/anthropics/rattle/blob/main/README.md#L79-L90)
- **Runtime vs proof semantics subtlety:** Rattle has no runtime contract check; AIScript's README §5 says "runtime checks, exact expression" in test/debug. Any adoption must be a deliberate *hybrid* design, not a drop-in copy; this is an inference, not a claim from Rattle.
