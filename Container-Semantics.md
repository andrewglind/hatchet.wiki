# Container Semantics: `Array` and `Map` are value types

This is Hatchet's **largest deliberate divergence from Haxe**. In Haxe, `Array` and `Map` are objects
— every binding is a *reference* to one shared container, so a mutation made through any of them is
visible through all of them. Hatchet lowers them to `std::vector` / `std::map` **by value**: assignment
and parameter passing **copy** the container. There is no shared-container runtime to lean on (that is
the point of targeting bare C++98), so the divergence shows up in four places:

1. **Parameters.** Containers are passed `const&`. Mutating a parameter (`items.push(x)`,
   `items[i] = v`, `tags.set(k, v)`, `tags.remove(k)`, in-place `sort`/`reverse`/…) is the classic
   Haxe idiom for filling a caller's list — and it is exactly what the value lowering cannot express.
   Hatchet **lints every such mutation** at the Haxe line, ahead of the C++ `const` error:

   ```text
   warning: World.hx:31: fill: `push` mutates `items`, an Array parameter — Haxe containers
   are shared by reference (the caller would see this change), but Hatchet passes containers
   by value (`const&`), so the mutation is lost and the generated C++ will not compile; …
   ```

2. **Local aliases.** `var b = a; b.push(x);` copies in Hatchet — `a` is unchanged, where Haxe would
   mutate the one shared array. This is *not* linted (a local working copy is usually the intent in
   retro-target code, and Hatchet's `copy()`-free spelling of it is idiomatic here); write
   `var b = a.copy();` if you want the copy to be visible in the Haxe semantics too.

3. **Fields.** `this.items = items;` stores a copy into the field, where Haxe would store a reference
   to the caller's container. Later mutations of the field are the class's own; later mutations of the
   original do not reach the field.

4. **Returns.** Returning a container returns a copy. Mutating a returned container does not affect the
   one the function read from.

## Idiomatic patterns

In preference order:

- **Hold the container in a class and pass the object.** Classes *are* reference types (objects are
  pointers), so a `Roster` class owning an `Array<Unit>` gives you Haxe-style shared mutation through
  the object — `squad.add(u)` works from anywhere, one container, no copies:

  ```haxe
  class Roster {
      public var units(default, null):Array<Unit>;
      public function new() { units = []; }
      public function add(u:Unit):Void { units.push(u); }
  }
  ```

- **Return the result** instead of mutating an argument: `function doubled(xs:Array<Int>):Array<Int>`.
- **Mutate a local copy** when a working copy is genuinely what you want.

Conversely, when value semantics are what you *want* — small objects copied freely, composed by value,
no heap — an **`abstract Name(U)`** (see [Value Types & Abstracts](Value-Types-and-Abstracts)) is the
deliberate tool: it carries methods like any class but behaves like a `struct`, matching the
value-object idiom of hand-written C++.

A future evolution may pass mutated container parameters by non-const reference (restoring Haxe
semantics at the parameter boundary); until then, the lint is the contract.
