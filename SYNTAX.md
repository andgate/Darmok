# Syntax

This document specifies the current concrete-syntax design. Sections marked
**provisional** intentionally record incomplete choices.

## 1. Structural principles

The following are **decided**:

1. Function declarations begin with `fn`.
2. Curly braces delimit statement blocks and structural bodies.
3. Term-level calls use parentheses and comma-separated arguments.
4. Term-level whitespace application is not supported.
5. Semicolon is an expression operator, not a statement terminator.
6. Statements in a block are separated by a newline/whitespace rule.
7. A function has either an expression body or a statement-block body.
8. An entry file may execute top-level code without declaring `main`.

## 2. Function declarations

### 2.1 Expression body

An equals sign introduces exactly one expression:

```darmok
fn square(x: Int): Int = x * x

fn compose(f, g) = |x| f(g(x))

fn observed(value) = Console.write("observed"); value
```

An expression body returns the value of its expression. `return` is not valid
inside an expression body.

### 2.2 Statement-block body

Braces introduce a block of statements:

```darmok
fn calculate(x, y) {
    let z = bar(x, y)
    let q = baz(x, z)
    return (z, q)
}
```

A non-`Unit` block-bodied function must explicitly return a value on every
reachable path. A `Unit` function may reach the closing brace.

There is no implicit return from the last statement in a braced function body.

### 2.3 Parameters and result annotations

Parameter and result annotations use colon syntax:

```darmok
fn lookup(key: Key, table: Table Key Value): Option Value = ...
```

Whether exported functions must carry explicit annotations is **open**.

## 3. Calls

Calls always use parentheses:

```darmok
foo()
bar(x, y)
decode(File.read(path))
```

These are not calls:

```text
bar x y
decode bytes
```

Whether calls support named arguments, optional arguments, or automatic
partial application is **open**. Explicit lambdas are always sufficient for
partial application:

```darmok
let add_ten = |value| add(10, value)
```

## 4. Semicolon sequencing

Semicolon is the lowest-precedence expression operator:

```text
left; right
```

It evaluates `left`, discards that value, then evaluates and returns `right`.
Chains evaluate from left to right and return the final value:

```darmok
fn prepare(value) = validate(value); normalize(value); value
```

The first expression is not required to produce `Unit` in the current design.
Whether discarding a non-`Unit`, pure value produces a warning is **open**.

A semicolon never closes a declaration or statement. Because it requires a
right operand, a newline immediately after `;` continues the same expression.

## 5. Newline-delimited statements

The following rule is **decided in intent** and **provisional in exact lexical
form**.

Within a statement block, a newline ends the current statement when:

1. the lexer is at the current block's delimiter depth;
2. all parentheses, brackets, literals, and nested constructs opened by the
   statement are complete; and
3. the final token does not require a following operand or clause.

Newlines are ignored inside parentheses and other unfinished delimiters:

```darmok
let result = calculate(
    first,
    second,
    third,
)
```

They are also ignored where an operator or introducer requires continuation:

```darmok
let total =
    first
    + second
```

Because `;` requires a right operand, this is one sequenced expression:

```darmok
log(value);
audit(value)
```

Blank lines and comment-only lines do not create empty statements.

The eventual grammar must define the continuation-token set explicitly. It
must not rely on indentation width or editor behavior.

## 6. Bindings and mutation

The following spelling is **provisional**:

```darmok
let immutable = compute()
var mutable = initial()
mutable = update(mutable)
```

The design requires immutable bindings by default and explicit local mutation.
Whether `let` and `var` are the final keywords remains open.

Bare assignment must not ambiguously mean either declaration or mutation.

## 7. Control and matching

`match` is an exhaustive expression:

```darmok
fn length(values: List a): Nat =
    match values {
        Nil => 0
        Cons(_, rest) => 1 + length(rest)
    }
```

Match arms use `=>`. Their bodies are expressions unless a future grammar
explicitly provides a statement-block arm.

Conditionals may appear as block statements:

```darmok
if invalid(value) {
    return None
}
```

The spelling of expression-valued conditionals is **open**. In particular, the
language has not chosen between `if ... then ... else ...` and brace-based
expression branches.

Loop forms are **provisional**. Examples currently use `for` for readability,
but no loop grammar has been accepted.

## 8. Datatypes

The current datatype style is **provisional but strongly preferred**:

```darmok
data Option a {
    None
    Some(a)
}

data List a {
    Nil
    Cons(a, List a)
}
```

Constructors use the same parenthesized application syntax as functions:

```darmok
Some(value)
Cons(head, tail)
```

Record syntax, named constructor fields, and generalized algebraic datatypes
are open.

## 9. Types and constraints

Angle-bracket type-variable declarations are not used:

```text
fn map<A, B>(...)
```

Type variables are inferred or implicitly quantified from the signature.

Constraint types use Haskell-style `=>` notation:

```darmok
Functor f, Show a => (a -> Text) -> f a -> f Text
```

The placement of constraints in a combined `fn` declaration remains **open**.
The `where` spelling used in some design examples is not yet accepted syntax.

Whitespace type application such as `List a` is **provisional**. Rejecting
term-level whitespace calls does not require rejecting whitespace in the
separate type grammar.

## 10. Effects and handlers

The language will have typed effects, effect polymorphism, and algebraic
handlers. Their concrete syntax is **open**.

Examples may use the provisional notation:

```darmok
Path -> Config ! {File, Throw ParseError}
```

This notation must not be treated as settled merely because it appears in the
example corpus.

## 11. Top-level scripts

An entry file may mix declarations with executable top-level statements:

```darmok
fn greet(name) {
    Console.write_line(name)
}

let name = Args.get(0)
greet(name)
```

No `main` declaration is required. The exact restrictions on executable code
in imported modules are open and specified as a semantic question rather than
a parser question.

## 12. Comments and literals

Comment spelling, string interpolation, numeric literal suffixes, raw strings,
and escape rules are **open**. Examples use familiar C-like literals only as
placeholders.

## 13. Grammar status

A complete EBNF is intentionally deferred until the open questions above are
resolved. The first parser grammar must make newline termination and semicolon
sequencing explicit rather than implementing semicolon insertion.
