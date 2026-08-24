# Design Notes

## Codename

The project is temporarily called **Darmok**. This is not the final language
name. The repository and examples should refer to it as a codename until a name
is deliberately selected.

## Language thesis

Build a general-purpose functional language in which effects and important
memory behavior are statically understood, ordinary programming remains
high-level, and the same semantic information can support efficient native,
parallel, and accelerator execution.

The language should feel pleasant before it becomes clever.

## Goals

- Readable production code with explicit structural boundaries.
- Lightweight functional definitions without Haskell's layout-heavy
  equational style.
- Algebraic datatypes, pattern matching, inference, and typeclasses.
- Direct-style typed effects rather than monad-transformer plumbing or manual
  error propagation.
- Strict native execution without a JVM dependency.
- Managed memory for ordinary code.
- Optional regions and uniqueness for low-level and numerical code.
- A single language suitable for scripts, applications, systems components,
  compilers, and eventually accelerator workloads.
- First-class tooling: formatter, diagnostics, package management, testing,
  documentation, and reproducible builds.

## Non-goals

- Python source or ecosystem compatibility.
- A JVM implementation as the defining runtime.
- Requiring programmers to annotate ordinary code with pervasive lifetimes.
- Being only a GPU or numerical DSL.
- Recreating Haskell syntax wholesale.
- Recreating C semantics because the language uses braces and calls with
  parentheses.
- Treating MLIR or LLVM as the language's semantic core.

## Current surface identity

The intended description is:

> A lightweight ML-style language with curly braces, parenthesized calls, and
> an explicit statement form for low-level work.

Functions use one declaration keyword with two body alternatives:

```darmok
fn pure_expression(x) = transform(x)

fn procedural_work(x) {
    let prepared = prepare(x)
    mutate(prepared)
    return finish(prepared)
}
```

The distinction is syntactic, not a division into two runtimes or type systems.

Semicolon is deliberately retained as a compositional expression operator:

```darmok
fn observed(x) = log(x); x
```

It is never a statement terminator.

## Settled decisions

As of 2026-08-24:

- `fn` is required for function declarations.
- No mandatory `main` function.
- Entry files may behave like scripts.
- Curly braces delimit structural and statement bodies.
- Calls use `function(argument, ...)` syntax only.
- Term-level whitespace application is rejected.
- Statement blocks use newline/whitespace boundaries, not terminators.
- `;` sequences expressions and returns the right-hand value.
- Expression-bodied functions use `=`.
- Braced function bodies use explicit `return` for values.
- Angle-bracket generic binders such as `<A, B>` are rejected.
- Haskell/ML/Idris-style types, ADTs, and typeclasses are primary influences.
- Typed algebraic effects are part of the language's reason to exist.
- Python interoperability is not an adoption goal.
- Darmok is a codename only.

## Important separations

### Expression versus statement

Expression bodies stay compact. Braced blocks support statements, loops,
mutation, and early return. Both lower to one typed core.

### Effects versus capabilities

Effects describe observable behavior. Capabilities describe authority or
available resources. Address spaces, regions, and parallel algebra should not
be dumped indiscriminately into an effect row.

### Surface language versus compiler infrastructure

The language requires its own typed core representation. LLVM or MLIR may be
lowering infrastructure but should not dictate source semantics.

### Functional semantics versus functional aesthetics

The language values higher-order functions, immutable data, ADTs, and
compositional effects. It does not require every implementation to avoid local
mutation or loops.

## Open design questions

The following need answers before a serious parser or type checker:

1. Exact newline continuation algorithm.
2. Comment and literal syntax.
3. Immutable and mutable binding keywords.
4. Conditional expressions versus conditional statements.
5. Loop forms and iterator protocol.
6. Tuple, record, and named-field syntax.
7. Type-variable naming and implicit quantification rules.
8. Whitespace type application.
9. Curried versus n-ary function types and partial application.
10. Placement of typeclass constraints on `fn` declarations.
11. Effect-row and handler syntax.
12. Deep versus shallow handlers and operation semantics.
13. Module boundaries and imported initialization.
14. Managed-heap implementation and cyclic data.
15. Region and uniqueness syntax and rules.
16. FFI contract.
17. Scope of shape/dependent types.
18. User-defined operators and precedence.
19. Source-file extension after the final language name is selected.

## Development order, if resumed

1. Resolve the syntax corpus and write an EBNF.
2. Specify a small typed core and reference evaluator.
3. Implement parsing, inference, ADTs, pattern matching, and effects.
4. Differentially test compiled behavior against the evaluator.
5. Add native CPU code generation and one memory strategy.
6. Build diagnostics, formatting, modules, packages, and tests.
7. Add regions and unique buffers.
8. Add structured parallel arrays and a parallel IR.
9. Explore accelerator lowering only after the CPU language is pleasant.

This order is a record of intent, not a commitment to implement the language.
