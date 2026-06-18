# Standalone Projects and the Prelude

Hatchet transpiles a **standalone** project — plain Haxe with no `extern` interop layer — with no
special setup: cross-file types resolve, a type used without an explicit `import` (legal for
same-package Haxe) still has its header pulled in, and the **standard-library prelude is generated
automatically**.

Hatchet owns that prelude — it knows which headers its supported idioms need (`NULL`/`<stdlib.h>`,
`sprintf`/`<stdio.h>`, `<math.h>`, `std::string`/`std::vector`/`std::map`, …) — so it **always emits a
prelude header** into each output directory and includes it from every generated header. A standalone
project therefore compiles out of the box. The prelude header is named `StdAfx.h` by default;
`--stdafx MyGame` renames the source/header pair.

If you provide a prelude source (`StdAfx.hx`, or the configured name), its `@:headerCode` is **merged**
with the required headers (de-duplicated), so your custom pragmas/includes are kept and nothing is
doubled. `@:include` is still available on any file — `@:native` or not — for headers beyond the
prelude; a system header in angle brackets is emitted verbatim (`#include <string>`), a project header
stays relative and quoted.
