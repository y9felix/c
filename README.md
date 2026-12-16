# C

- [philosophy.md](philosophy.md) — C99 systems development philosophy
- [style.md](style.md) — C99 systems programming style

## Methodology

`philosophy.md` and `style.md` were synthesized from the source literature using a fixed five-rule resolution hierarchy and four-phase editorial process:

### Resolution Hierarchy

1. **Suckless Supremacy (`suckless > all`):** `suckless-philosophy.md` and `suckless-style.md` hold absolute veto power on any point they explicitly address. Silence is not a veto.
2. **Majority Wins:** When Suckless is silent and remaining sources conflict, the position backed by the majority of addressing sources wins.
3. **Minimalism Tie-Breaker:** When Suckless is silent and two sources conflict (`1 vs 1`), the most minimalistic rule wins (fewer rules, less syntactic ceremony, fewer lines/abstractions, lower cognitive overhead).
4. **Complexity Filter:** A single-source rule (`1 vs 0`) is kept only if it reduces code, architectural, operational, or cognitive complexity; formatting ceremony and domain-specific baggage (kernel macros, compiler extensions, OOP/web ceremony) are dropped.
5. **Cross-File Harmony:** `philosophy.md` (design and architecture) and `style.md` (code form and mechanics) reinforce each other without contradiction, with principles restated in C99 systems programming terms.

### Process

1. **Evidence extraction:** Extract verbatim normative statements from each source, tagged by source, kind, and topic slug.
2. **Decision resolution:** Group statements by topic and settle conflicts and edge-case tensions strictly via the hierarchy.
3. **Drafting:** State each rule once in its proper jurisdiction (`philosophy.md` or `style.md`) with explicit cross-references and compilable C99 examples.
4. **Verification:** Audit quote fidelity, cross-file consistency, and zero-warning compilation under `cc -std=c99 -pedantic -Wall -Wextra`.

## Sources

### Primary Foundation

- *Philosophy* — suckless.org (`suckless-philosophy.md`)
- *Style* — suckless.org (`suckless-style.md`)
- *Basics of the Unix Philosophy* — Eric S. Raymond, *The Art of Unix Programming*, Ch. 1 §6 (`Unix-philosophy.md`)
- *The Rise of "Worse is Better"* — Richard Gabriel (`worse-is-better.md`)
- *Choose Boring Technology* — Dan McKinley, 2015 (`choose-boring-technology.md`)
- *You Aren't Gonna Need It* — C2 Wiki / Extreme Programming (`You-arent-gonna-need-it.md`)
- *Our Software Dependency Problem* — Russ Cox (`Dependency-problem.md`)
- *Notes on Programming in C* — Rob Pike (`Notes-on-Programming-in-C.md`)
- *STYLE(9) — Kernel Developer's Manual* — OpenBSD (`OpenBSD-style.md`)
- *Linux Kernel Coding Style* — Linux Kernel Documentation (`Linux-style.md`)

### Extended Literature

- *A Plea for Lean Software* — Niklaus Wirth, *IEEE Computer*, Feb 1995 (`A-Plea-for-Lean-Software.md`)
- *Hints for Computer System Design* — Butler W. Lampson, *ACM Operating Systems Review*, Oct 1983 (`Hints-for-Computer-System-Design.md`)
- *No Silver Bullet — Essence and Accident in Software Engineering* — Frederick P. Brooks, Jr., 1986 (`No-Silver-Bullet.md`)
- *Out of the Tar Pit* — Ben Moseley and Peter Marks, 2006 (`Out-of-the-Tar-Pit.md`)
- *Simple Made Easy* — Rich Hickey, Strange Loop, 2011 (`Simple-Made-Easy.md`)
- *The Emperor's Old Clothes* — C. A. R. Hoare, 1980 ACM Turing Award Lecture (`The-Emperors-Old-Clothes.md`)
- *The Humble Programmer* — Edsger W. Dijkstra, 1972 ACM Turing Award Lecture (`The-Humble-Programmer.md`)
