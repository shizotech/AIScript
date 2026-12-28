
okay now this is a new project and a new idea of mine.
See the AI writes the code now, which means the classic languages designed for humans in the first place dont really hold up with how AI works and what AI needs to work properly especially on large codebases.
Now there have been new languages to tackle that, but they are all kinda immature in my opinion and not yet there.
My vision is a language which combines low-level with high-level program flow.
E.g. the AI can write low level modules and then test/use these modules in more high level like "program flow scripts"
I will try to explain what I mean

Here are examples of low level AI oriented new languages which bring good concepts to the table:

https://github.com/anomalyco/blood -> fast recompilation and good testing system

https://github.com/anthropics/rattle -> Contracts for functions and AI agents

Now the problem is rust has a really fucking ugly syntax but is a good approach on memory safety (other than C++)
And the whole "borrow checker" thing is neat.

Now, I personally (as a human) love C++ and its syntax,
but C++ classes and boilerplate are unneccessary for AI.
Class and type convertion can be troublesome even tho the
underlying memory structure is roughly the same for different classes of the same thing.
(e.g. two different string classes like std::string and a custom String class need conversion
constructors and shit like that, even both act on the same memory layout and or do
roughly the same, which causes alot of buffer copies because each class holds their own memory buffer)


For the high level part, I developed a language similar to python/javascript (but without the fuck-ups) called shizoscript
C:\Users\neu\source\repos\shizoscript3 (you may only access this via command line because the builtin file tools may restrict access to external directories)
This is a good high level language. It bundles low level C++ code and makes it easy for llms to write programs quickly.
However it obviously is not as fast as natively compiled code and only got a "strict" typesafe mode lately.
It also has a "kernels" module for low level algorithms, which is kinda almost what I have in mind with this project here too.

So I want a plan for a new language, which combines low level code with high level architecture / program design
and compiles all of this at the end into very high speed machine code.
With all the good concepts from the other languages (contracts, fast recompilation, easy testing, memory safety, ...)
and without all the fuck up like this ugly ass rust syntax and rust's stupid naming scheme for everything.

As for the syntax, I do like C++ but I do agree that its syntax might not be best suited for LLMs to work with.
Think of something, dont make it as ugly as rust. LLM's probably dont need classes and boilerplate but still need to be able to create proper and searchable modules.
The "high level" part also needs syntax, maybe oriented on shizoscript but optimized for llm's
And maybe with type safety instead of shizoscript's dynamic approach.

A further consideration is the way source files should be structured and parsed, because instead of
just reading source files "line-by-line" in the traditional sense, it would make WAY more sense
to give the llm tools to properly parse source files directly from high level (e.g. function signatures and contracts only to get an overview of what functions exist)
down to precisely getting the code, references and where its used in the codebase from tools made for this,
not "command line greps and manual searching"
Maybe even tools to precisely replace single functions as a whole so the LLM doesnt always have to write the
code to be replaced in full (like replace a function in a source file just by name and new code to save tokens)

Additionally to that, the language obviously also needs a system for threading (concurrency), locking, interacting with existing C/C++ binaries.
