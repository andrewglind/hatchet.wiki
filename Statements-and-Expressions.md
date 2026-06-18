# Statements & Expressions

## Construction & member access

- `super(...)` initializer lists.
- `.`-vs-`->` selection via type inference (including inherited fields).
- Anonymous-struct-to-temporary expansion (typed, untyped, nested).
- Array / map / object literals.

## Containers

`Array`→`std::vector` and `Map`→`std::map` with their container ops:

- **Array** — `push`/`insert`/`pop`/`shift`/`unshift`/`length`/`indexOf`/`lastIndexOf`/`contains`/
  `remove`/`reverse`/`concat`/`slice`/`copy`/`join`/`filter`/`sort` (the last two take a lambda:
  `filter` builds a kept-elements vector, `sort` is an in-place insertion sort driven by the
  comparator).
- **Map** — `get`/`exists`/`set`/`remove`/`keys` (each an inline loop/expression, no `<algorithm>`
  dependency).

Containers are **value types** in the generated C++ — Haxe's are shared by reference, and mutating an
`Array`/`Map` *parameter* is linted at the Haxe line (see [Container Semantics](Container-Semantics)
for the full divergence and the idiomatic patterns).

Haxe's **auto-extending array writes** — `a[i] = v` past the end grows the vector first (an inline
`resize`), matching Haxe rather than letting C++ `operator[]` run off the end.

## Loops

`for` over a range, an array, an anonymous array literal (`for (i in [1,2,3])`), or a map
(`for (v in m)` over values, `for (k => v in m)` over key/value pairs, via a `std::map` iterator);
array & map comprehensions.

A `for` loop over anything other than a range, an `Array`, or a `Map` (a custom `Iterator`/`Iterable`)
is a hard error rather than a guess (see [Diagnostics](Diagnostics)).

## Functions & closures

- **Module-level functions** (`function f(...) {...}` → a namespace free function, public ones
  declared in the header, `private` ones `static` in the `.cpp`).
- Closures inlined into a loop for `Array.map`/`filter`/`sort`, or lowered to free functions for a
  top-level `final` binding (an arrow param's type may be left off and taken from the binding's
  function-type annotation — `Cross:(Vec, Vec) -> Float = (a, b) -> …` types `a`/`b` as `Vec`).

## Strings

`String` methods (`charAt`/`charCodeAt`/`indexOf`/`lastIndexOf`/`substr`/`substring`/`toUpperCase`/
`toLowerCase`/`split`), `String.fromCharCode`, `StringBuf` (an `add`/`addChar`/`toString` accumulator
over `std::string`), and the `StringTools` statics (`replace`/`trim`/`startsWith`/`endsWith`/`hex`) —
all mapped to `std::string` expressions; string interpolation and `+` concatenation (built as a
`std::string` — text appended directly and numeric operands formatted into type-bounded buffers, so no
value-guessed buffer can overflow; interpolation also supports the `$ident` shorthand).

## Operators & casts

- The `??` null-coalesce and NULL-guarded `?.`.
- `cast` (C-style cast for `cast(expr, T)`, passthrough for `cast expr`).
- The `(expr : Type)` type ascription (a compile-time hint that drives inference, e.g.
  `([] : Array<Int>)`).

## `switch`

On an integer/enum subject → a C++ `switch`; on a `String` subject → an `if`/`else if` chain, since
C++ case labels must be integral. With **constant patterns** — literals, negated numeric literals, and
enum constants (bare or `EnumType.Member`-qualified), with the wildcard `case _:` lowering to
`default:`, comma alternatives (`case A, B:`), and the or-pattern (`case 1 | 2:` — in pattern position
`|` means *or*, exactly as in Haxe, and lowers to two case labels).

**Destructuring of parameterized enums** — `case Add(a, b):` switches on the tag and binds one typed
local per non-`_` capture from the variant's payload fields, with a side-effecting subject hoisted so
it evaluates once (a destructuring pattern must be its case's only alternative, payload positions take
only plain captures or `_`, and a bare capture pattern `case x:` stays flagged rather than emitted as
a broken label).

**Haxe's `break` semantics are preserved**: Haxe `switch` has no break of its own, so a `break` in a
case body exits the enclosing *loop* — inside a generated C++ `switch` it routes through a hoisted flag
checked after the switch (`f = true; break;` … `if (f) break;`), chaining through nested switches,
while a `break` in a loop nested *within* a case body stays bound to that inner loop (`continue` needs
no help — C++ gets it right natively) — including a `switch` used in **value position**
(`var x = switch (e) { … }`), which desugars to a hidden temporary assigned inside a statement
`switch`.

## Diagnostics, exceptions & intrinsics

- `trace(...)` (with `--no-traces` to strip it).
- `throw` / `try` / `catch` exception handling (a thrown `String` is coerced to `std::string`; a typed
  `catch (e:T)` maps the exception type; an untyped/`Dynamic` catch becomes the non-binding
  `catch (...)` — so it may catch but cannot *use* the value: referencing the caught name there is a
  hard error, since C++ `catch (...)` binds nothing; see [Memory Ownership](Memory-Ownership) for
  unwind behaviour).
- The `Math` / `Std` / `Sys` intrinsics (`Std.int`/`Std.string`/`Std.parseInt`/`Std.parseFloat`/
  `Std.random` → inline `(int)`/`sprintf`/`strtol`/`atof`/`rand()`).
