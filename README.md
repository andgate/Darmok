# Darmok

> **Darmok is a project codename. The language's final name is undecided.**

Darmok is a design for a strict, native, general-purpose functional language
with algebraic data types, type inference, typeclasses, typed effects, and
low-level escape hatches that do not dominate ordinary code.

The language aims to combine:

- the lightweight type and datatype vocabulary of ML, Haskell, and Idris;
- a compact curly-braced surface designed for large, readable programs;
- direct-style effectful programming with statically visible effects;
- managed ordinary programming plus regions and uniqueness where control is
  valuable;
- native execution and, eventually, structured CPU/GPU parallelism.

It is not intended to be hosted by Python, tied to the JVM, or restricted to
GPU programming. Files may be directly executable without declaring `main`.

## A first impression

```darmok
data Option a {
    None
    Some(a)
}

fn square(x: Int): Int = x * x

fn first_positive(values: List Int): Option Int {
    for value in values {
        if value > 0 {
            return Some(value)
        }
    }

    return None
}

fn observed(value) = Console.write("observed"); value
```

The semicolon in the last definition is an expression-level sequencing
operator. It is not a statement terminator. Statements inside braces are
separated by the language's newline rule.

Function calls always use parentheses:

```darmok
decode(File.read(path))
```

Whitespace application such as `decode bytes` is not supported for terms.

## Status

This repository currently contains language-design documentation, not a
compiler. It separates established decisions from provisional syntax and open
questions so future work does not accidentally turn examples into commitments.

| Document | Purpose |
| --- | --- |
| [SYNTAX.md](SYNTAX.md) | Lexical and concrete syntax, including newline boundaries and `;` |
| [TYPES.md](TYPES.md) | Type inference, ADTs, typeclasses, effects, and future resource typing |
| [SEMANTICS.md](SEMANTICS.md) | Evaluation, functions, blocks, scripts, effects, and memory behavior |
| [DESIGN.md](DESIGN.md) | Goals, non-goals, settled decisions, and unresolved questions |
| [examples/TOUR.md](examples/TOUR.md) | A compact corpus used to test the surface design |

## Specification status words

The documents use three informal status labels:

- **Decided**: part of the current design unless deliberately revisited.
- **Provisional**: the concept is wanted, but its spelling or detailed rule may
  change.
- **Open**: no choice has been made.

No claim of formal soundness or stability is made yet.
