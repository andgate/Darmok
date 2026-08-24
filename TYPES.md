# Type System

This document records the intended static semantics. It is a design contract,
not yet a formal calculus.

## 1. Goals

The type system should provide:

- strong static typing with local inference;
- parametric polymorphism without angle-bracket binders;
- algebraic data types and exhaustive pattern matching;
- higher-order functions;
- typeclasses with principled constraint resolution;
- typed, polymorphic algebraic effects;
- resource and uniqueness information where low-level code requires it;
- useful diagnostics without requiring ordinary code to expose compiler proofs.

The source should feel lightweight even when the compiler's internal reasoning
is sophisticated.

## 2. Inference and quantification

The starting point is Hindley-Milner-style inference, extended carefully for
typeclasses and effects.

Free type variables in a signature are implicitly universally quantified:

```darmok
fn identity(value: a): a = value
```

means approximately:

```text
forall a. a -> a
```

The language does not require:

```text
fn identity<a>(value: a): a
```

The identifier convention that distinguishes implicit type variables from
named type constructors is **open**. Examples use lowercase variables and
capitalized constructors because that makes accidental quantification easier
to diagnose.

## 3. Function types and arity

Unary function types use `a -> b`.

The relationship between comma-separated source parameters and the core
function type is **open**. In particular, the design must choose whether:

- `fn add(x, y)` has an uncurried `(a, b) -> c` type; or
- it is surface sugar over `a -> b -> c`.

Automatic partial application is not assumed. Explicit lambdas remain
available and make closure creation visible:

```darmok
let add_ten = |value| add(10, value)
```

## 4. Algebraic data types

Datatypes are closed sums of constructors, and constructors may carry product
data:

```darmok
data Result error value {
    Error(error)
    Ok(value)
}
```

Pattern matching must be checked for exhaustiveness and unreachable arms.
Whether open variants, GADTs, or row-polymorphic records are included is open.

## 5. Typeclasses

Typeclasses provide ad-hoc polymorphism without nominal inheritance:

```darmok
class Eq a {
    fn equal(left: a, right: a): Bool
}
```

Constraints use `=>` in types:

```text
Eq a, Hash a => a -> HashCode
```

The design must eventually specify:

- instance coherence and overlap;
- orphan-instance policy;
- resolution scope;
- higher-kinded class parameters;
- associated types versus functional dependencies;
- dictionary representation and specialization;
- termination rules for instance search.

Coherent, predictable resolution is more important than maximum expressivity.

## 6. Effects

Function types may describe observable computational effects. Pure functions
carry an empty effect row and receive the quietest syntax.

The intended model includes:

- inferred effect rows;
- effect polymorphism for higher-order functions;
- user-defined algebraic effects;
- handlers that remove or reinterpret effects;
- non-resumptive effects such as typed failure;
- one-shot resumptions as the initial general resumptive model.

Conceptually:

```text
load : Path -> Config ! {File, Throw ParseError}
map  : (a -> b ! e) -> List a -> List b ! e
```

The notation is provisional.

Effects describe observable behavior. Ordinary managed allocation should not
automatically make a semantically pure function effectful.

## 7. Effects, capabilities, and resources

The design intentionally distinguishes three concerns:

| Concern | Examples | Intended representation |
| --- | --- | --- |
| Observable behavior | failure, I/O, async, random | effect rows and handlers |
| Authority/resources | filesystem access, allocator, device | capabilities and resource types |
| Parallel laws | accumulation, atomics, barriers | structured operations with explicit laws |

These may interact, but they should not be flattened into one miscellaneous
effect row.

## 8. Memory and uniqueness

The long-term model is hybrid:

- a convenient managed world for ordinary application values;
- lexical regions for scoped, deterministic bulk allocation;
- unique or affine values for destructive update and zero-copy transforms.

Ordinary code should not carry pervasive ownership or lifetime annotations.
Low-level APIs may expose ownership explicitly.

The concrete type rules are open, including:

- whether the initial managed heap uses tracing collection or optimized
  reference counting;
- representation of cycles;
- region escape checking;
- unique-to-shared conversion;
- references between managed and regional objects;
- FFI pinning and device memory;
- lifetime rules for captured resumptions.

## 9. Dependent information

The design should not prevent lightweight dependent indices useful for arrays
and shapes:

```text
Matrix m n Float
```

Full dependent typing is not an initial commitment. If types depend on values,
those values must come from a pure, total, phase-appropriate fragment. Effects
must not run during type checking merely because a runtime term appears in a
type.

## 10. Public interfaces

It is open whether exported definitions require explicit types and effect
signatures. A likely compromise is:

- infer local and private definitions aggressively;
- require or strongly encourage stable exported contracts;
- never allow inference to hide an observable effect from tooling.

## 11. Soundness obligations

Before implementation claims soundness, the core language must define and test:

- generalization and any value restriction;
- principal types in the presence of effects and classes;
- handler typing and effect elimination;
- resumption multiplicity;
- mutation and region escape;
- uniqueness preservation;
- FFI trust boundaries;
- optimization preservation for parallel transformations.
