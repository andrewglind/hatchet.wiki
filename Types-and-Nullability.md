# Types & Nullability

- **`Float`** lowers to C++ `double` (64-bit, matching Haxe's `Float` on every official target — never
  `float`, which would silently halve the precision); genuine single-precision is available as
  `Single` or hxcpp's `cpp.Float32` → C++ `float` (and `cpp.Float64` → `double`).
- **Division semantics are preserved**: `/` always yields `Float`, so two statically-known-integer
  operands divide as `double` (`a / b` → `((double)(a) / b)`; `Std.int(a / b)` truncates back, as in
  Haxe); `%` with a float operand lowers to `fmod` (C89 `<math.h>`, portable to VC6 — C++ `%` is
  integer-only).
- The full **shift set** including the unsigned `>>>` / `>>>=` (no C++ spelling — lowered through an
  `unsigned int` cast, `(int)((unsigned int)a >> b)`).
- **`Null<T>`** and optional value-structs lower uniformly to `T*` (with matching heap-allocation at
  call sites); `Map.get(k)` lowers to an iterator with an existence check.
- **`final` constants** lower to namespace-scoped `static const` (no `#define`), namespace-qualified
  across boundaries.
