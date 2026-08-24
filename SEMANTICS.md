# Semantics

This document records the intended execution model. Details marked open must be
resolved before a conforming implementation can exist.

## 1. Evaluation strategy

Darmok is strict. Function arguments and compound expressions are intended to
evaluate in a deterministic order. Left-to-right evaluation is the current
design direction and should become a firm rule before implementation.

Purity and effects are semantic properties tracked by types; strict evaluation
does not imply imperative semantics.

## 2. Expression-bodied functions

```darmok
fn square(x) = x * x
```

The expression after `=` is the complete body. Calling the function evaluates
that expression and returns its value.

`return` is not valid within this body form. An expression body may still
perform any effects permitted by the function's inferred or declared type.

## 3. Statement-block functions

```darmok
fn calculate(x, y) {
    let z = bar(x, y)
    let q = baz(x, z)
    return (z, q)
}
```

The braced body is a sequence of newline-delimited statements. It does not
derive its return value from the final statement.

`return value` exits the current function with `value`. All reachable paths of
a non-`Unit` function must return. A `Unit` function may fall through its
closing brace.

Early return is structured local control flow. Whether the core elaborates it
to a private non-resumptive effect or another representation is an
implementation matter unless observable behavior differs.

## 4. Semicolon

Semicolon is the sequencing expression:

```text
first; second
```

Its dynamic semantics are:

1. evaluate `first`;
2. discard the resulting value;
3. evaluate `second`;
4. return the value of `second`.

Thus:

```darmok
fn trace(value) = Console.write("trace"); value
```

returns `value` after performing the console operation.

Semicolon does not terminate statements or declarations. A parser may not
implement newline handling by inserting semicolon tokens because that would
confuse two distinct language constructs.

## 5. Statement boundaries

Inside a block, the newline rule identifies statement boundaries. It is part of
the language grammar, not merely formatter convention.

At minimum, newlines do not terminate a statement:

- within unfinished delimiters;
- after an operator requiring a right operand;
- after an introducer such as `=` that requires a body;
- before a required continuation clause.

Indentation is for readability and canonical formatting. Indentation width
must not change program meaning.

## 6. Bindings, scope, and mutation

The intended semantic distinctions are:

- immutable local binding;
- explicit mutable local storage;
- assignment only to a mutable place;
- lexical scope and deterministic end of local scope.

The final surface keywords are unsettled. Shadowing policy and closure capture
of mutable locals are open.

Local mutation may be semantically hidden when it cannot escape or be observed.
This allows an externally pure function to use an efficient imperative
implementation.

## 7. Pattern matching

`match` selects the first matching arm after evaluating its scrutinee once.
Patterns bind immutable names. Matches over closed datatypes must be exhaustive.

Guard order, view patterns, active patterns, and effectful guards are open.

## 8. Files as scripts

An entry file has an executable top-level body. It may declare functions and
types and then evaluate top-level statements without a `main` wrapper.

The execution model for imports is open. The preferred safety direction is:

- entry files may execute effectful top-level statements;
- imported modules expose declarations and pure initialized values;
- importing a module should not silently perform arbitrary I/O.

This policy must be reconciled with useful module initialization before it is
made normative.

## 9. Effects and handlers

Effect operations execute in direct style and are reflected in types. A handler
may interpret an operation, eliminate an effect from a computation's type, and
possibly resume the suspended computation.

Initial general resumptions are one-shot: a handler may resume a captured
continuation at most once. Non-resumptive operations such as typed failure do
not expose a useful resumption.

The semantic specification must eventually define:

- deep versus shallow handlers;
- handler lookup order;
- whether operations are first-order or may themselves accept computations;
- cleanup when a handler does not resume;
- interaction with exceptions, cancellation, and async;
- capture of mutable, regional, and unique values;
- tail-resumption optimization without semantic changes.

## 10. Memory behavior

Ordinary allocation is intended to be managed and semantically unobservable
except for resource exhaustion. Regions provide scoped allocation and bulk
reclamation. Unique values permit destructive update when no observer can see
an alias.

The memory manager is not selected. Finalization, weak references, cycles,
pinning, and out-of-memory behavior remain open.

Any resumption that captures a regional value must not outlive that region.
This is a required safety property even though its exact type rule is unknown.

## 11. Native and parallel execution

Native CPU execution is an early target. GPU execution is a later lowering of
structured parallel computations, not a separate source language.

Effects can establish whether transformations and placements are legal, but
they do not by themselves discover profitable parallelism. Arrays, shapes,
`map`, reductions, scans, and other structured operations will need explicit
semantics and an intermediate representation above hardware-specific lowering.

## 12. Foreign calls

A native foreign-function boundary is necessary for operating systems,
hardware APIs, and existing native libraries. Python interoperability is not a
language goal.

The FFI must eventually specify ownership transfer, callbacks, unwinding,
pinning, layouts, calling conventions, and which foreign behavior is trusted or
represented as an effect.
