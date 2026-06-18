# Conditional Compilation & Escape Hatches

Haxe `#if FLAG` / `#elseif FLAG` / `#else` / `#end` map to the C++ preprocessor (`#ifdef` /
`#elif defined(FLAG)` / `#else` / `#endif`), and **boolean conditions over flags** map each flag
through `defined(…)` (`#if (DREAMCAST && !DEBUG)` → `#if (defined(DREAMCAST) && !defined(DEBUG))`;
version comparisons like `haxe_ver >= 4` have no `defined(…)` mapping and stay a hard error).

The escape hatches:

- `untyped <expr>` passes an expression through to C++ verbatim.
- A statement-level `@:include("…")` emits an `#include` at that point.
- `@:cppFileCode('…')` injects verbatim C++ in a body.

---

See [Metadata](Metadata) for the full `@:include` / `@:cppFileCode` semantics and the rest of the
metadata Hatchet honours.
