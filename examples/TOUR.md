# Syntax Tour

This corpus tests whether the language remains readable across different
styles. It is illustrative: spellings called provisional in the specification
are still provisional here.

## Script entry

```darmok
fn greet(name: Text) {
    Console.write("Hello, ")
    Console.write_line(name)
}

let name = Args.get(0)
greet(name)
```

There is no required `main`.

## Compact expressions

```darmok
fn identity(value: a): a = value

fn square(value: Int): Int = value * value

fn compose(first, second) = |value| first(second(value))

fn trace(value) = Console.write("trace"); value
```

The semicolon in `trace` is sequencing inside one expression.

## Statement-heavy function

```darmok
fn checksum(bytes: Buffer Byte): Word32 {
    var hash = 2166136261

    for byte in bytes {
        hash = hash ^ cast(byte, Word32)
        hash = hash * 16777619
    }

    return hash
}
```

There are no statement terminators.

## Datatypes and matching

```darmok
data Option a {
    None
    Some(a)
}

data List a {
    Nil
    Cons(a, List a)
}

fn first(values: List a): Option a =
    match values {
        Nil => None
        Cons(value, _) => Some(value)
    }
```

## Early return

```darmok
fn first_positive(values: List Int): Option Int {
    for value in values {
        if value > 0 {
            return Some(value)
        }
    }

    return None
}
```

## Typeclasses

The class and implementation spellings are provisional; the constraint type
is the important part.

```darmok
class Eq a {
    fn equal(left: a, right: a): Bool
}

impl Eq Bool {
    fn equal(left, right) =
        match (left, right) {
            (True, True) => True
            (False, False) => True
            _ => False
        }
}
```

Conceptual constrained type:

```text
Eq a => (a, a) -> Bool
```

## Effects

All punctuation in this section is provisional.

```darmok
effect File {
    fn read(path: Path): Bytes
    fn write(path: Path, bytes: Bytes): Unit
}

effect Throw error {
    fn throw(error: error): Never
}

fn load(path: Path): Config ! {File, Throw ParseError} =
    decode(File.read(path))
```

A future handler must support direct style and initially one-shot resumptions.

## Sequencing versus statement boundaries

```darmok
fn example(value) {
    let prepared = prepare(value)
    log(prepared); audit(prepared)
    return finish(prepared)
}
```

The block has three statements. The middle statement contains a sequencing
expression with two operands.

## Multiline call

```darmok
fn render(user) {
    let page = Html.document(
        title(user),
        navigation(user),
        content(user),
    )

    return page
}
```

Newlines inside the call do not terminate the binding statement.

## Regions and uniqueness

The feature is intended; this syntax is only a placeholder.

```darmok
fn normalize(values) {
    region scratch {
        let buffer = Buffer.copy(scratch, values)
        normalize_in_place(buffer)
        return Buffer.freeze(buffer)
    }
}
```

The final design must prevent `buffer` from escaping `scratch` and must define
how the returned frozen value is allocated.
