# Validation

The test suite is self-contained — it needs nothing outside this repository. Alongside the unit tests
and the header/body codegen checks (which build small synthetic programs in a temp directory), the
**bundled-example compile gate**
([`tests/example_compile.rs`](https://github.com/andrewglind/hatchet/blob/main/tests/example_compile.rs))
transpiles the standalone
[`examples/shapes`](https://github.com/andrewglind/hatchet/tree/main/examples/shapes) project,
compiles the generated C++ together with its hand-written `main.cpp` under
`g++ -std=c++98 -pedantic -Wall`, runs it, and checks the output — so it validates not just that the
code compiles but that it *behaves* (virtual dispatch through owned base pointers, the enum `switch`,
ownership cleanup). It locates a compiler via `HATCHET_GXX`, else `g++` on `PATH`, else a default MSYS2
install, and skips only if none is found.

```bash
cargo test                 # whole suite; the compile gate is skipped if no C++ compiler is present
HATCHET_GXX=/path/to/g++ cargo test   # point it at a specific compiler
```

Beyond the in-repo gate, [**anachrjsonistic**](https://github.com/andrewglind/anachrjsonistic) — a
small, standalone C++98 JSON library — has been re-implemented in Haxe and transpiled with Hatchet. It
is the end-to-end exercise for `abstract` types: the library's read cursor (a class with an
`operator[]` and a spread of implicit conversion operators) is expressed as a Haxe `abstract` whose
`@:op([])` and `@:to` methods lower to exactly those C++ operators, and its object/cursor pair
reproduces the by-value type cycle a hand-written JSON header has to break. The same Haxe source
compiles **both** under hxcpp and, via Hatchet, under `g++ -std=c++98` — and the transpiled library
parses and reads values identically to the original C++.

Hatchet was also developed against a larger private Haxe codebase whose output is built on real Visual
C++ 6.0 / Windows 98 hardware; that project is the author's offline validation harness and is not part
of the shipped test suite.

## The native boundary contract

For `extern` types — those whose implementation is provided by hand-written C++ — Hatchet **stays
faithful to the Haxe names (as renamed by any `@:native`) and never reads the C++ header**. It emits
exactly what the Haxe code says (`x.data = …` for a Haxe field `data`), and it does not rewrite names
to match a presumed native struct. If an `extern` stub and its C++ definition disagree, the generated
C++ simply fails to compile and the developer reconciles the two. This is the intended division of
labour, not a transpiler limitation: the transpiler describes intent in Haxe terms, and the C++
compiler is the backstop that enforces agreement with the native side.
