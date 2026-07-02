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
  call sites); `Map.get(k)` lowers to an iterator with an existence check. A `Null<T>` over a *value*
  `T` (e.g. **`Null<String>`**) is an **owned** heap pointer: `null` is `NULL`, assigning a value
  heap-wraps (`new T(v)`, freeing any prior value), a value-position read dereferences (`NULL` → a
  default `T`), `!= null` is a real pointer check, and the destructor frees it.
- **A plain `String` is non-nullable** — it lowers to a value `std::string`, which has no null. So
  `s == null` / `s != null` on a value `String` is a hard error (a value string is never null): test
  emptiness with `s != ""`, or use **`Null<String>`** for a genuinely nullable string. The one
  exception is an **optional `?s:String`** parameter, which defaults to `""`, so a "was it passed?"
  check legitimately reads as `s.empty()`.
- **`final` constants** lower to namespace-scoped `static const` (no `#define`), namespace-qualified
  across boundaries.
- **Pointer interop types** — `cpp.RawPointer<T>` / `cpp.Star<T>` → `T*`, `cpp.ConstStar<T>` →
  `const T*`, and `cpp.Void` → `void` (so `cpp.RawPointer<cpp.Void>` is `void*`). `Dynamic` / `Any` in
  an emitted position also erase to `void*`. These and the `.raw` idioms have their own page — see
  [Raw-Pointer Interop](Raw-Pointer-Interop).
