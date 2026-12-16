# C99 systems programming style

Companion to `philosophy.md`. This specification governs C99 code form, layout, and mechanics for modern glibc-based Linux systems. Architectural design and workflow live in `philosophy.md`.

## 1. Prime rule and consistency

1.1 Consistency across a project outranks personal preference. Hold the same style throughout the entire codebase.

1.2 These rules are guidelines. A project may relax a rule for a concrete reason, and that choice then applies uniformly across the project.

1.3 When patching existing upstream code, match the surrounding formatting and naming instead of mixing styles mid-file. Do not introduce new compiler extensions (§2.1), comments (§14.1), or `bool` (§11.5) unless existing upstream signatures, headers, or build flags require them.

1.4 Typography never decorates. Do not draw banners, boxes, or ornament.

## 2. Language, platform, and toolchain

2.1 Use strict ISO C99 (`-std=c99`) without language or compiler extensions. Do not use `__attribute__`, `typeof`, statement expressions (`({ ... })`), inline assembly, `fallthrough` pseudo-keywords, `__builtin_` calls, `__maybe_unused`, `__dead`, `__BEGIN_DECLS`, or custom integer aliases such as `u8` to `u64`. Use `uint8_t` to `uint64_t` from `<stdint.h>` where exact bit width matters. Strict C99 is kept to hold the language small, not for cross-platform portability.

2.2 Begin every `.c` file with `#define _GNU_SOURCE` on line 1 before the first `#include` (§3.1) to expose the full Linux and `glibc` interface.

2.3 Build with `cc -std=c99 -pedantic -Wall -Wextra`. Every build must produce zero warnings.

2.4 Do not use the `register` storage class specifier.

2.5 Do not embed inline assembly in `.c` files. When architecture-specific assembly is unavoidable, isolate it in `.S` source files with C99 prototypes in a header.

## 3. File layout

3.1 Every `.c` source file follows this exact top-to-bottom order:

1. `#define _GNU_SOURCE` on line 1 (§2.2).
2. System, kernel, and `glibc` headers (§4.1).
3. Local headers (§4.2).
4. Macros (§12).
5. Types (§11).
6. Forward declarations, used only when required for mutual recursion or file-scope tables (§7.2). Include parameter names.
7. Global variables (§8).
8. Function definitions, ordered bottom-up with callees defined before callers and `main` last (§7).

3.2 Separate top-level sections and adjacent function definitions with one blank line.

## 4. Headers

4.1 Place system, kernel, and `glibc` headers first, in alphabetical order, in angle brackets (`<stdio.h>`). When a system header requires another header to precede it, place the prerequisite first.

4.2 Place local project headers after one blank line, in alphabetical order, in double quotes (`"util.h"`).

4.3 A header must never `#include` another header. The `.c` file includes prerequisite headers in order before including the local header. Headers carry no include guards, and each header is included at most once per translation unit. Remove unused `#include` directives.

4.4 Declare every non-`static` function other than `main` in a header included by both its defining `.c` file and all of its callers. Declare functions shared across modules in a shared header. Define functions used in one `.c` file as `static` inside that `.c` file (§3.1, §7.2), except for `static inline` functions in headers (§12.3).

4.5 Include parameter names in all header function declarations. Omit `extern` on function declarations. Variables declared in a header must use `extern`.

4.6 A header contains only declarations, types, and macros. It never defines functions or variables, with the single exception of `static inline` functions of three lines or fewer (§12.3).

4.7 Types from an external library must not appear in local headers shared across modules. Confine them inside the wrapper `.c` file.

## 5. Whitespace, indentation, and line length

5.1 Use tabs for indentation and spaces for alignment. Place tabs only at the beginning of a line so code aligns at any tab size. Multi-line macros are the one exception and indent with spaces (§12.4). A tab displays 8 columns wide, and one tab equals one indentation level.

5.2 Indent a wrapped continuation line with the block's leading tabs plus four spaces. Never place spaces before a tab, and never use more spaces than one tab width except inside multi-line macros (§12.4).

```c
	z = a + really + long + statement + that + needs +
	    two + lines;
```

5.3 Do not wrap lines. Keep each declaration, statement, prototype, and data initializer on a single line. Wrap only when an expression is too complex to read without splitting. Never split user-visible strings across lines because splitting breaks `grep`.

5.4 Leave no trailing whitespace at the end of any line or on blank lines.

5.5 Put one statement per line. Do not use the comma operator to avoid braces. Do not chain assignments (`a = b = 0;`). Avoid tricky compound expressions.

5.6 More than three levels of indentation means the function needs restructuring. Flatten it with early returns (§17.1), `goto` unwinding (§17.2), or helper functions (§7.5).

## 6. Blocks and braces

6.1 Place `{` on the same line as the control keyword, preceded by one space, except for function definitions (§7.1).

6.2 Place `}` on its own line unless it continues the same statement (`else`, `while` in a `do`-`while`).

6.3 A single simple one-line statement takes no braces. Use braces when an outer statement encloses an inner control statement or block (`if`, `for`, `while`, `do`, `switch`), when a single statement spans multiple wrapped lines, or on every branch of an `if`/`else` chain when any branch of that chain needs braces.

```c
for (;;) {
	if (foo) {
		bar();
		baz();
	}
}

while (foo) {
	if (bar)
		baz();
}

if (foo) {
	bar();
} else {
	baz();
	qux();
}

if (foo)
	bar();
else
	baz();
```

6.4 Write an explicit `continue;` indented on the next line for an empty loop body.

```c
for (p = buf; *p != '\0'; p++)
	continue;
```

## 7. Functions

7.1 Put the return type and modifiers on line 1, the function name and parameter list on line 2 at column 0, and the opening `{` on line 3 at column 0. This lets `grep ^function_name(` locate any definition. Separate function definitions with one blank line.

```c
static void
usage(void)
{
	fprintf(stderr, "usage: %s [file ...]\n", program_invocation_short_name);
	exit(1);
}
```

7.2 Define functions and global variables not used outside their translation unit as `static`. Order function definitions bottom-up (callees before callers) so redundant `static` prototypes are unnecessary. Use forward declarations only when required for mutual recursion or file-scope table initializers.

7.3 Use ANSI definitions with full prototypes, and write `(void)` for zero parameters. Delete unused parameters in ordinary functions. Where a function must match a fixed signature (such as a function-pointer table or a signal handler, §15.5), silence an unused parameter with `(void)name;` as the first statement of the body.

7.4 Put no space between a function name and `(`. Never declare a function inside another function. Omit a trailing `return;` at the end of a `void` function.

7.5 A function performs one task and fits on one or two screens (roughly 24 to 48 lines) with at most 10 local variables, unless it is a flat `switch` or linear sequence with shallow nesting. Split functions that track too many locals or branches into `static` helpers with descriptive `snake_case` names (§13.1).

7.6 Procedure names state what they do (`read_first_line`). Value-returning function names state what they return. A predicate tested in a condition reads unambiguously at the call site (`valid_size(x)`, not `check_size(x)`).

7.7 Return conventions follow the name (mandatory for public functions, recommended for `static` functions):

- An action function returns `0` on success and `-1` on error, with `errno` set where applicable. Callers test `< 0` (§16.3).
- A predicate returns non-zero for true and `0` for false.
- A function returning a computed value signals failure with an out-of-range value, typically `NULL` for pointers.

7.8 Replace multiple boolean parameters with one `unsigned int flags` bitmask whose bits are `enum` constants (§12.1).

7.9 Variadic functions use `<stdarg.h>` and pair every `va_start` with `va_end`.

## 8. Variables and declarations

8.1 Place all local variable declarations at the top of their block before the first executable statement, separated from the statements by one blank line. Do not mix declarations and code, and do not declare variables in `for` loop headers.

8.2 Bind `*` to the variable or function name, never to the type (`char *path;`).

8.3 Initialize in a declaration only with compile-time constants. Never call a function in an initializer; declare at the top of the block, then assign in executable code.

8.4 Declare `struct` members and global variables one per line. Trivial uninitialized locals of the same non-pointer type may share a line (`int i, j;`). Do not sort local declarations.

8.5 Use global variables only when needed (`static` when local to one file, §7.2), and give them descriptive names that stand without prose (§13.2). Never hide mutable state inside function-local `static` variables (`philosophy.md` §3.2).

8.6 Write `unsigned int`, never bare `unsigned`.

8.7 Write `NULL` for the null pointer constant. Never write `0` or `(void *)0` where a null pointer is meant, except when passing a null pointer to a variadic function where an explicit cast `(type *)NULL` is required.

## 9. Keywords, operators, and spacing

9.1 Put one space after control keywords (`if`, `else`, `for`, `while`, `do`, `switch`, `case`, `return`).

9.2 Put no space after `(` or `[`, and no space before `)` or `]`. Put one space after every `,` and after every `;` inside a `for` header.

9.3 Write `sizeof` with parentheses and no space (`sizeof(*p)`). Put no space between a type cast and its operand (`(unsigned char)c`).

9.4 Put one space on each side of binary and ternary operators (`= += -= *= /= %= &= |= ^= <<= >>= + - * / % < > <= >= == != & | ^ && || << >> ? :`). Put no space after unary prefix operators (`& * + - ~ ! ++ -- sizeof`), no space before unary postfix `++` or `--`, and no space around `.` and `->`.

9.5 Use parentheses only where operator precedence requires them, where mixed bitwise, logical, or shift expressions are unclear without them, or where the compiler warns without them.

9.6 Any clause of a `for` header may be left empty (`for (;;)`).

## 10. Switch

10.1 Align `case` and `default` labels in the same column as `switch`.

10.2 Only empty stacked `case` labels may fall through. Every `case` that executes statements ends with `break`, `return`, `continue`, `goto`, or a process-terminating call (`exit(3)`, `err(3)`). Include a `default:` branch in every `switch`.

```c
switch (value) {
case 0:
	prepare();
	break;
case 1:
case 2:
	process();
	break;
default:
	break;
}
```

## 11. Types

11.1 Do not name user-defined types with a `_t` suffix.

11.2 Do not `typedef` builtin integer, floating-point, or pointer types.

11.3 Use `typedef` only for opaque `struct` types whose members are hidden inside a single `.c` file. Name the `typedef` in `CamelCase` and spell its `struct` tag identically.

```c
typedef struct Table Table;
```

11.4 A transparent `struct` whose members callers access directly is not `typedef`'d. Name its tag and members in `snake_case` (§13.1) and write `struct list_node *np` explicitly.

11.5 Do not use C99 `bool`, `_Bool`, or `<stdbool.h>`. Use standard integer types (§16).

11.6 Use `enum` for semantically grouped integer constants and `#define` otherwise (§12.1).

11.7 Declare major `struct`s first in the Types section of the `.c` file (§3.1), or in a shared header when several `.c` files use them. Order members by logical grouping when cache locality demands it, or from largest alignment and size to smallest to avoid padding waste.

## 12. Macros, enums, and conditional compilation

12.1 Constants are `#define` in `ALL_CAPS`. Related integer constants are an `enum` with `ALL_CAPS` enumerators.

```c
#define MAXSZ  4096
#define MAGIC1 0xdeadbeefU

enum {
	DIRECTION_X,
	DIRECTION_Y,
	DIRECTION_Z
};
```

12.2 Parenthesize every compound constant expression and every use of a macro parameter in an expression (`#define LIMIT (MAXSZ - 1)`). A single literal token or feature-test macro needs no parentheses.

12.3 Replace function-like macros with `static` functions wherever possible. Never write `inline` in a `.c` file. Use `static inline` only on functions of three lines or fewer defined in a header (§4.6) to replace a macro without unused-function warnings.

12.4 Wrap multi-statement macros in `do { ... } while (0)` with no trailing semicolon in the definition. Indent lines inside a multi-line macro with four spaces per level, never tabs, with one space before each trailing backslash.

```c
#define WARNAT(msg) do { \
    fprintf(stderr, "%s:%d: ", __FILE__, __LINE__); \
    fputs((msg), stderr); \
    fputc('\n', stderr); \
} while (0)
```

12.5 A macro must not affect control flow (`return`, `goto`, `break`, `continue`), depend on a magic local variable name in the caller, be usable as an lvalue, mutate an argument as an lvalue, or declare local variables. Statement expressions are forbidden (§2.1) and `__`-prefixed names are reserved by C99. If a macro needs a local variable or mutates an argument, write a `static` function instead.

12.6 Name function-like macros in `ALL_CAPS` so callers know arguments may evaluate more than once. Never pass an expression with side effects as a macro argument.

12.7 Variadic macros are permitted using `__VA_ARGS__`. Never invoke a variadic macro with an empty variadic argument list.

12.8 Enforce compile-time layout and constant invariants with a portable C99 negative-array-size declaration:

```c
#define STATIC_ASSERT(name, cond) typedef char static_assert_##name[(cond) ? 1 : -1]
```

12.9 Keep `#if` and `#ifdef` out of `.c` function bodies. Put build-time conditionals in headers supplying either the real declaration or a `static inline` no-op stub of three lines or fewer, or test a compile-time constant (`0` or `1`) in an ordinary `if` so the compiler type-checks the disabled branch. Do not add `#ifdef` branches for other platforms or hypothetical configurations (`philosophy.md` §8.3).

## 13. Naming

13.1 Function names, variable names, non-opaque `struct` tags, `struct` member names, and `goto` labels use lowercase `snake_case` (`max_phys_addr`, `read_first_line`, `valid_size`, `free_buf`). Single-word names and short locals (`i`, `np`, `buf`, `tmp`) take no underscores. Do not begin an identifier with `_`, and do not use uppercase in these names.

13.2 Use minimum length and maximum information. Locals are short (`i`, `fp`, `np`, `buf`, `tmp`). Globals, `struct` members, and cross-file functions carry enough information to be understood without comments (§14.1). Names like `foo` or `tmp1` are forbidden.

13.3 Keep names symmetrical within a family (`max_phys_addr` pairs with `min_phys_addr`, not `lowest_address`).

13.4 Do not encode the type in the name (no Hungarian notation).

13.5 Opaque `typedef` types use `CamelCase` (§11.3). Macros and `enum` constants use `ALL_CAPS` (`DIRECTION_X`).

13.6 Avoid externally visible names in prefixes reserved by C99 or `glibc`: `str`, `mem`, `is` or `to` followed by a lowercase letter, `E` followed by a digit or uppercase letter, and any leading underscore.

13.7 Name every `goto` label after the cleanup action it performs in lowercase `snake_case` (`free_buf`, `close_file`). Never number labels (`err1`, `err2`).

## 14. Comments

14.1 Do not write comments (`/* */` or `//`) anywhere in `.c` or `.h` files. Include no file description headers, `LICENSE` blocks, docblocks, section banners, inline explanations, lint markers (`FALLTHROUGH`, `NOTREACHED`), `#endif` annotations, editor modelines, or commented-out code. Project copyright and license notices belong in the repository's `LICENSE` file.

14.2 When code, data, or a type is not immediately clear on its own, rename identifiers (§13), simplify the data structure (§11), or split and rewrite the logic (§7.5) until the C code speaks for itself.

## 15. Pointers, qualifiers, and memory

15.1 Size allocations from the dereferenced target pointer (`sizeof(*p)`), never from a repeated type name. Never cast the `void *` return value of `malloc`, `calloc`, `realloc`, or `reallocarray`. Check the result at once.

```c
if (!(p = malloc(sizeof(*p))))
	err(1, "malloc");
```

15.2 Allocate or resize arrays with `calloc(n, sizeof(*p))` or `reallocarray(p, n, sizeof(*p))`, or check `n > SIZE_MAX / sizeof(*p)` for overflow before calling `malloc(n * sizeof(*p))`.

15.3 When repeated expressions reach into the same indexed element, bind a pointer to it (`np->left`, not `node[i].left`). Use a local variable to distill a repeated compound expression.

15.4 Apply `const` consistently to read-only pointer parameters (`const char *s`, `const struct config *cfg`). Place `const` and `volatile` accurately relative to `*`: `volatile char *p` qualifies `*p`, `char *volatile p` qualifies `p`, and `const volatile uint32_t *reg` describes a read-only hardware register.

15.5 A global flag modified inside a signal handler has type `volatile sig_atomic_t`. A local variable modified after `setjmp` or `vfork` and read after `longjmp` or `vfork` returns is qualified `volatile`.

15.6 In multithreaded code, mutexes protect data coherence while explicit reference counts or single-owner transfer manage heap object lifetime.

## 16. Conditions and boolean values

16.1 Use compound assignment and test in `if` and `while` conditions (as in §15.1) unless the expression is too complex to read without splitting.

16.2 Use `!` to test pointers against `NULL` and integers against `0`. Write explicit comparisons (`strcmp(a, b) == 0`, `*p == '\0'`) where zero means equality or a NUL terminator so equality is not confused with falsity.

16.3 When a function returns `-1` for error, test `< 0`, not `== -1`.

```c
if (open_file(path) < 0)
	err(1, "%s", path);
```

## 17. Error handling and command-line conventions

17.1 Return or exit early on failure instead of nesting the normal path.

17.2 Use forward-only `goto` to unwind when a function acquires multiple resources. If no cleanup is needed, return directly. Place labels at column 0 at the bottom of the function in reverse acquisition order, named for the resource each releases (§13.7), so every exit path frees only what was acquired. For a one-shot CLI tool, the kernel reclaims process memory on fatal exit, so freeing memory immediately before dying is optional unless error-path tests run under a leak checker, while persistent external state such as temporary files and locks must always be cleaned up. Libraries and daemons must free all resources on every path and return errors to callers without exiting.

```c
static int
read_first_line(const char *path, char **out)
{
	FILE *fp;
	char *buf;
	int ret = -1;

	if (!(fp = fopen(path, "r")))
		return -1;
	if (!(buf = malloc(BUFSZ)))
		goto close_file;
	if (!fgets(buf, BUFSZ, fp))
		goto free_buf;
	*out = buf;
	ret = 0;
	goto close_file;
free_buf:
	free(buf);
close_file:
	fclose(fp);
	return ret;
}
```

17.3 Exit status is `0` on success and non-zero (`1` by default) on error.

17.4 Report errors uniformly per project either through `err(3)`, `errx(3)`, `warn(3)`, and `warnx(3)` from `<err.h>` or through one small project-local variadic helper (`eprintf`) built on `vfprintf(stderr, ...)` and `exit(1)`. Never end a non-`void` function with a call to a custom helper like `eprintf`, because without compiler extensions the compiler cannot see that it terminates and `-Wreturn-type` will fire (§2.3); use `err(3)`, `errx(3)`, `exit(3)`, or return an error instead.

17.5 Keep diagnostic messages concise, lowercase, accurately spelled, free of trailing periods, and on a single source line (§5.3). Avoid flooding logs on repeated errors in long-running loops.

17.6 Write usage messages to `stderr` in manual-page synopsis form (`usage: prog [-12aDde] [-f file] operand [opt]`) with boolean flags grouped in digits-uppercase-lowercase order, argument flags alphabetical, and the runtime program name (`argv[0]`, `argv0`, or `program_invocation_short_name`), then exit non-zero.

17.7 Parse command-line options with `getopt(3)`, not `getopt_long`. Sort option letters alphabetically in both the option string and the `switch` cases. Validate numeric arguments with `strtol(3)` or `strtoul(3)`, checking `errno`, `endptr`, trailing characters, and explicit bounds. Never use `atoi`, `atol`, or `atoll` on untrusted input.
