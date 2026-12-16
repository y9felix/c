# C99 systems development philosophy

Companion to `style.md`. This specification governs design, architecture, and workflow for C99 systems software targeting modern glibc-based Linux systems. Code form and C99 mechanics live in `style.md`. These principles guide judgement. A project may relax a rule for a concrete reason if the choice holds uniformly across that project.

## 1. The creed

1.1 Quality software is simple, minimal, and usable. Its marks are simplicity, clarity, and frugality.

1.2 Software is written for an experienced technical user. Do not bend interfaces or workflows to add decorative chrome for casual users. If a tool needs a hundred-page manual, its design is broken.

1.3 Separate "simple" from "easy". Simple is an objective structural property meaning one role, one concept, and no unnecessary interleaving of unrelated concerns. Easy is relative familiarity or low initial typing effort. Judge every design choice by the simplicity of the resulting binary and runtime behavior, never by typing convenience.

1.4 Two methods exist to construct a design: make it so simple that it obviously has no deficiencies, or make it so complicated that it has no obvious deficiencies. Only the first method yields reliable software. Paying the design cost up front makes goals realistic so projects reach completion.

1.5 Volume of code is a liability, not progress. Every line adds reading, testing, and defect cost, and complexity grows faster than linearly with volume. Removing lines while preserving or improving behavior is engineering progress.

1.6 Respect human cognitive limits. Working memory holds roughly five to seven interacting concepts at once, which directly motivates the local-variable and three-level nesting limits in `style.md` (§5.6, §7.5). A system no single engineer can comprehend in full should probably not be built.

1.7 Separate essential complexity (domain rules, external protocols, hardware conformity, unavoidable change) from accidental complexity (unnecessary mutable state, tangled control flow, speculative hooks, feature bloat). No language or tool eliminates essential complexity, so engineering effort goes into deleting accidental complexity and flattening dependency graphs.

1.8 Complex code produces bloated, slow, inconsistent, and vulnerable software. Do not defend or patch a rotten design out of pride in its line count. Scrap it and rewrite it cleanly.

1.9 Frugality is an architectural property, not a late patch. Keep code, memory, and CPU usage modest. Reject Parkinson's Law (software expanding to fill available memory) and Reiser's Law (software growing slower faster than hardware grows faster).

1.10 Use plain systems vocabulary: `struct`, type, variable, pointer, function, table, and module. Reject object-oriented anthropomorphisms such as `class`, `instance`, `method`, and `inheritance`.

## 2. Order of qualities

2.1 When design qualities conflict, rank them strictly:

1. **Simplicity**, of the implementation first.
2. **Correctness**, held strictly within the reduced scope (§2.3).
3. **Design and interface consistency**, which yields to implementation simplicity in edge cases without becoming erratic.
4. **Completeness**, the first quality to drop.

2.2 Simplicity of implementation outranks simplicity of interface. When a smoother interface demands a complex implementation, keep the implementation simple and let the caller do a small amount of explicit work. Interrupted Linux system calls return `EINTR`, and callers retry explicitly:

```c
while ((n = read(fd, buf, sizeof(buf))) < 0 && errno == EINTR)
	continue;
```

2.3 Achieve correctness by shrinking scope, never by tolerating wrong behavior. Every supported case must work reliably. When a rare case adds implementation complexity or inconsistency, drop that case.

2.4 Ship the working core first. A simple, correct implementation covering 50% to 80% of the problem beats 100% never delivered, and real use shows which remaining cases matter. The core must be right; a broken half is not a foundation.

2.5 Follow Unix interface conventions when they cost no implementation complexity (§5.1). Never complicate the implementation to buy interface symmetry.

## 3. State, data, and control

3.1 Mutable state is the largest source of accidental complexity. Every bit of mutable state doubles the reachable state space, breaks referential transparency, and contaminates callers. Apply two rules to state in C99: **avoid** and **separate**.

3.2 Avoid derived state and hidden state. Store only authoritative inputs; recompute derived values unless profiling proves recomputation is a bottleneck. Pass data explicitly through function parameters with `const` pointers for read-only access. Never hide mutable state in function-local `static` variables, and minimize file-scope globals (`style.md` §8.5).

3.3 Separate four distinct layers inside a C99 program:

- **Essential state.** Plain structs holding authoritative domain data and their invariants.
- **Essential logic.** Pure, deterministic functions taking `const` inputs with zero side effects, making reasoning and unit testing direct.
- **Accidental state and control.** Caches, indexes, and concurrency pools added strictly after measurement, isolated so bypassing them yields slower but identical results.
- **I/O boundaries.** Thin imperative layers (`read`, `write`, `poll`, sockets, file parsing) converting raw bytes to and from internal structs.

3.4 Data dominates. Design and organize the data structures before writing functions; once the data layout is right, the algorithms become short and clear.

3.5 Prefer plain transparent structs, flat arrays, and integer indices over tangled pointer graphs and getter/setter wrappers. Flat structures eliminate access-path dependence and allow bulk copying, scanning, and freeing.

3.6 Almost every program needs only four data structures, alone or composed: the array, the linked list, the hash table, and the binary tree. Use standard `qsort` and `bsearch` for arrays, and write the few lines needed in place for lists, hash tables, and trees. Do not adopt generic container libraries, `<sys/queue.h>`, or `<search.h>`.

3.7 Fold knowledge into data. A `static const` lookup table or finite-state transition table is easier to verify than sprawling conditional logic. When complexity can live in data or in code, put it in data.

3.8 Pass a pointer to an object rather than an array and an index. A pointer names one object directly and avoids repeated indexing errors (`style.md` §15.3).

3.9 Keep control flow flat and explicit. Enforce the three-level nesting cap, return early on errors, and reserve forward-only `goto` strictly for centralized resource cleanup (`style.md` §5.6, §17.2).

3.10 Avoid shared-state multithreading by default. Shared mutable state with fine-grained locks destroys deterministic reasoning and invites races and deadlocks. Prefer single-threaded `poll(2)` event loops, Unix pipelines, and explicit ring buffers or queues that decouple producer and consumer timing. When threads are required, use mutexes strictly for data coherence and explicit reference counts for object lifetime (`style.md` §15.6), hold locks in a fixed global order, and never run blocking I/O under a lock.

## 4. Structure and interfaces

4.1 **Modularity without entanglement.** Splitting code across files does not create simplicity if modules share hidden globals or internal layouts. Decompose systems along orthogonal axes: operations declared in headers (what), data passed as explicit parameters (who), `static` implementations in `.c` files (how), queues or pipes separating timing (when and where), and policy kept out of mechanism (why). Keep headers flat with no nested `#include`s and no include guards so dependencies are explicit in each `.c` file (`style.md` §4.3).

4.2 **Composition.** Design tools to connect cleanly with other programs through plain, line-oriented text streams without demanding interactive prompts. Avoid binary formats and complex IPC until plain text is proven inadequate. Separate interactive front ends from workhorse back ends via a simple command stream, or expose a narrow C library API when a stream does not fit.

4.3 **Separation of policy and mechanism.** Policy shifts rapidly while mechanism shifts slowly. Keep mechanism in C functions and place policy in `static const` tables, command-line flags, simple config files, or a separate front-end process. Do not embed a scripting interpreter to hold policy.

4.4 **C99 encapsulation and open polymorphism.** Reject inheritance hierarchies. Use opaque `CamelCase` structs (`typedef struct Table Table;`, `style.md` §11.3) strictly to hide volatile implementation secrets or I/O handles, while keeping domain data transparent. When multiple implementations must satisfy one protocol, use a `const` struct of function pointers paired with a `void *ctx` context pointer:

```c
struct stream_ops {
	ssize_t (*read)(void *ctx, void *buf, size_t len);
	ssize_t (*write)(void *ctx, const void *buf, size_t len);
	int (*close)(void *ctx);
};
```

When a single operation needs caller-defined behavior (such as a filter predicate or visitor), accept a function pointer and `void *ctx` directly rather than building a mini-language or a full ops struct. For small fixed variant sets, prefer a flat `switch` or table lookup over function-pointer indirection.

4.5 **Do not hide power.** Abstractions conceal undesirable details such as hardware quirks or fragmentation, never desirable capabilities such as full-speed sequential I/O.

4.6 **Keep basic interfaces stable.** Public headers, file formats, and wire protocols accumulate callers quickly. Stabilize narrow external interfaces even while scrapping and rewriting internal implementations. During an unavoidable incompatible transition, keep a temporary compatibility shim or independent diagnostic tool as a place to stand.

4.7 **Reuse good ideas rather than forcing one generic module.** Reapplying a clean pattern in a specialized local form often beats stretching one bloated generic component across conflicting requirements.

4.8 **Parsimony.** Write a large program only after demonstrating that small composable tools cannot solve the problem. Large codebases breed sunk-cost attachment to failed designs.

## 5. Behaviour at the interface

5.1 **Least surprise.** Follow Unix conventions for options, streams, and exit status (`style.md` §17). Never make two interfaces look nearly identical while behaving subtly differently. Convention yields to §2.2 where following it costs implementation complexity.

5.2 **Silence.** When a program has nothing surprising to report, it emits nothing. Standard output feeds other tools; diagnostics belong on `stderr`.

5.3 **Repair and fail fast.** Handle expected external failures cleanly (`ENOMEM`, `ENOSPC`, `EINTR`, malformed input). When a program hits an unrecoverable error or broken invariant, fail immediately and noisily so corruption never propagates silently. Library and mechanism code returns errors to callers; only the top-level program decides to terminate. For a one-shot CLI tool, the kernel reclaims memory on fatal exit, while persistent external state such as temporary files and locks must always be cleaned up.

5.4 **Strict parsers, generous specifications.** Keep specifications simple and accommodating, but write strict parsers that reject malformed input cleanly rather than accepting ad-hoc supersets that spawn incompatible dialects and security holes.

5.5 **Robustness and transparency.** Robustness follows from transparency and simplicity. Avoid special cases because bugs cluster in their interactions. Accept empty files, empty lists, and empty strings cleanly because machine-generated input produces them. Keep formats inspectable with standard tools, and add small debugging hooks only when needed rather than building speculative inspection machinery.

5.6 **Clarity over cleverness.** Code is written for human readers first and compilers second. Never trade clarity for a minor speed trick. If you have to decipher a block twice, rewrite it. Comments are forbidden (`style.md` §14.1) because the compiler never checks them, they rot as code changes, and they clutter the page; types, names, and control structure carry the full explanation.

5.7 **Generation.** Avoid hand-hacking repetitive tables or state machines when a generator specification is simpler than the emitted C and the output is never edited by hand. Build generators as in-tree C programs or standard system scripts (`sh`, `awk`, `sed`, `make`) so they add zero external dependencies (§9).

## 6. Frugality and performance

6.1 Achieve speed in two distinct phases: architectural frugality from day one, followed by targeted tuning strictly after measurement.

6.2 **Architectural frugality.** Keep executables and working sets small (`style.md` §11.7) so data fits in CPU caches. Avoid hidden quadratic loops (`O(n)` lookup inside an `O(n)` scan). Quantize resources into fixed-size blocks or slabs when variable allocations cause fragmentation. Process oversized inputs in bounded sequential slices. Maintain headroom below roughly two-thirds capacity on shared resources and shed load cleanly under overload instead of thrashing. Centralize memory, cache, and thread budgets in the top-level program rather than letting libraries choose independent pools.

6.3 **Do not guess bottlenecks.** You cannot predict where a program spends its time. Never add a speed hack until profiling on the target machine proves one path dominates total runtime.

6.4 **Simple algorithms win when `n` is small.** And `n` is usually small. Fancy algorithms carry large constant factors and more bugs. Start with simple algorithms and brute force, and upgrade only when profiling proves `n` is large.

6.5 **Prototype cleanly before tuning.** Make a simple, frugal, correct implementation work first (§10.1), then optimize systematically for large wins at the smallest increase in local complexity. Premature local optimization blocks larger architectural wins later.

6.6 **Proven speed patterns after measurement.** When profiling confirms a bottleneck, apply localized techniques: separate the fast normal path from a bounded worst-case recovery path; split resources statically (per-worker arenas or dedicated buffers) to remove lock contention; arrange structs and files for sequential hardware prefetch; cache expensive results with conservative invalidation so stale data cannot survive; verify fast hints against authoritative truth before irreversible actions; batch sequential work and move non-urgent tasks to background queues.

6.7 **Safety checks stay enabled.** Never disable bounds checks, allocation overflow checks (`style.md` §15.2), or numeric validation (`style.md` §17.7) in production builds.

## 7. Reliability and fault tolerance

7.1 Simplicity precedes both informal reasoning and testing. If choosing between wrapping complex code in more tests or simplifying the design, simplify first.

7.2 **Informal reasoning prevents bugs.** Testing shows the presence of bugs, never their absence. Every production bug already passed the compiler and test suite. Reject guardrail programming (making blind edits and leaning on tests to catch mistakes). Identify each loop invariant and termination bound before writing the loop, and enforce static layout and constant invariants with `STATIC_ASSERT` (`style.md` §12.8).

7.3 **Test cheaply and thoroughly.** Write tests as small C programs and shell scripts run by `make`, with zero test-framework dependencies. Add a regression test for every bug fixed. Simulate allocation and I/O failures so every `goto` cleanup branch (`style.md` §17.2) executes, and run test suites under sanitizers and leak checkers (suppressing leak checks only for one-shot fatal-exit paths that intentionally skip `free()`). Pure functions (§3.3) make testing direct and make late refactoring safe (§8).

7.4 **Limits of formal proofs.** Full formal proofs are expensive, error-prone, and verify only conformance to a specification. Reserve formal verification for tiny critical protocols where the cost is justified.

7.5 **End-to-end reliability.** Only application-level checks (checksums, explicit commit acknowledgments, final state validation) guarantee correctness. Lower-level retries and transport checksums are performance optimizations, not correctness guarantees.

7.6 **Append-only logs.** Record durable state mutations as append-only logs of deterministic operations where recovery matters. Logs minimize random writes, survive crashes cleanly, and let derived indexes rebuild as verifiable hints.

7.7 **Atomic and idempotent actions.** State updates must complete fully or leave zero partial effect. On Linux filesystems, write complete output to a temporary file in the target directory, call `fsync(2)`, and commit with atomic `rename(2)`. Make recovery steps idempotent so repeating an interrupted step reaches the exact same state.

## 8. Build only what is needed

8.1 Implement a capability when it is actually needed, never when it is merely foreseen. Foreseen features usually turn out unnecessary or need a different shape.

8.2 Respect the asymmetry of change. A feature omitted today can be added once requirements are concrete, while a feature added prematurely can almost never be removed.

8.3 Delete dead code immediately: uncalled `static` functions, unused parameters, obsolete flags, unused struct fields, and stale headers. Include no speculative hooks, no `#if` or `#ifdef` branches for other platforms or hypothetical configurations, no placeholder struct fields, and no generalized library extracted from a single use site.

8.4 **Shallow roots of change.** Building only what is needed is not a license for sloppy hacks. Keep interfaces narrow and data decoupled from code so future changes touch one place.

8.5 Version persistent file formats and wire protocols, or build them from self-describing records, so formats can evolve without breaking existing readers. This costs almost nothing upfront and is hard to retrofit, yet never justifies adding speculative fields.

8.6 Invest upfront in flexibility only when the upfront cost is negligible, the delay cost is demonstrably high, and the requirement is near-certain.

8.7 Finish what you build now cleanly. A half-written function is not simplicity.

## 9. Platform and dependencies

9.1 **Target platform.** The platform is ISO C99 and a modern glibc-based Linux base system: the Linux kernel, `glibc` with `_GNU_SOURCE`, `cc`, `make`, `sh`, and core utilities. Using the base system directly is not taking an external dependency, and rewriting what `glibc` or Linux syscalls already provide is waste (except as noted in §3.6). Strict C99 without compiler extensions is kept as a simplicity boundary, not for cross-platform portability.

9.2 **Choose boring technology.** Prefer mature tools with well-understood failure modes over novel tools full of unknown unknowns. Treat novelty and external dependencies outside the base system as a strictly bounded budget with a default spend of zero (never more than a handful of justified exceptions across an entire system).

9.3 **Optimize globally.** Every external library or second language adds build, security, upgrade, and cognitive cost across the machine. Before adding anything outside the base system, design the solution using C99, `glibc`, Linux interfaces, and standard Unix tools, and adopt an external dependency only when the concrete cost of avoiding it is prohibitive.

9.4 **Replacing means removing.** When a new tool or library replaces an old one, complete the migration and delete the old dependency. Never maintain two ways of doing one thing.

9.5 **Avoid, copy, or wrap.** A little copying is better than a little dependency. When you need one small routine, read its code, build it with `-Wall -Wextra`, and copy only that piece in-tree (stripping comments from `.c` and `.h` files while preserving copyright and license notices in `LICENSE`) so you own every line. Adopt a full external library only for deep, vetted domains (such as SQLite, zlib, or audited cryptography).

9.6 **Inspect, qualify, wrap, and upgrade deliberately.** Before adopting a library, inspect its API clarity, source readability, compiler warnings, test coverage, bug and CVE history, maintenance health, license, and transitive dependencies. Isolate it behind a thin wrapper module so external types never leak into project headers (`style.md` §4.7). Write a small qualification test for the exact behavior you rely on and rerun it after system library updates. Pin versions and verify hashes when vendoring, audit diffs before upgrades, apply security fixes promptly, and periodically re-evaluate dependencies that stop changing to spot abandoned or unpatched upstream projects.

9.7 **Isolate untrusted input.** C provides no memory-safety isolation inside one address space. Run parsers handling complex untrusted input in a separate unprivileged process using Linux kernel mechanisms (`fork`, `chroot`, namespaces, `seccomp`, dropped capabilities).

## 10. Working method

10.1 **Prototype early.** Build a small prototype quickly to test assumptions, then throw away and rebuild the clumsy parts. A working binary exposes design flaws faster than paper diagrams and reveals which features need never exist.

10.2 **Grow incrementally.** Start with a minimal end-to-end executable skeleton and expand functionality step by step, keeping a compiling, working binary at every step.

10.3 **Delete aggressively.** The delete key is the strongest optimization and maintenance tool. Iterative passes that simplify structure and shrink code matter more than feature additions.

10.4 **Conceptual integrity and small teams.** Cohesive systems come from one designer or a small cohesive group sharing a unified vision, never from large committees adding compromises. Communication overhead grows rapidly with team size, and a technical lead must understand every component built.

10.5 **Parallel specification and design.** Author a module's interface specification and design together. An awkward or ambiguous specification signals a flawed design before coding starts.

10.6 **Short verifiable increments.** Deliver working increments validated against real use rather than long unverified milestones. Keep no artificial silos separating architects, coders, testers, and users.

10.7 **A program is a publication.** Polish every source file to be read by its maintainer years later. Because comments are forbidden (`style.md` §14.1), the structure, types, and names carry the entire explanation.
