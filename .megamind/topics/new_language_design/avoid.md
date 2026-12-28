# avoid — pitfalls

- **Don't copy Rust syntax while taking its safety.** Lifetimes (`&'a mut T`), turbofish (`::<T>`), `impl Trait + Send + 'static`, `where` clauses, `Send`/`Sync` marker-trait ceremony are the pain points — research alternatives that hide them.
- **Don't write code before the research is read.** README sketches are drafts; syntax/contract spelling is open.
- **Don't propose "grep and read everything" as the LLM workflow.** The whole point is typed AST-native tools (outline → body → uses → named replace).
- **Don't make classes/conversion types the default.** Structs (layout) + functions; same-layout views are zero-copy; ownership on buffers.
- **Don't assume blood/rattle are mature.** Verify what's actually implemented in their repos vs aspirational READMEs.
- **Don't let shizoscript's dynamic semantics leak into the new language.** Take its syntax conveniences, keep static typing strict by default.
