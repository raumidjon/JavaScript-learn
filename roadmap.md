# 🗺️ JavaScript Zero-to-Expert Mastery Roadmap

> _"If you complete this, you will never feel weak in JavaScript again."_

---

## 📌 HOW TO USE THIS ROADMAP

- Work **section by section** — each builds on the last
- For every topic: read → understand internals → do the exercise → explain it back in plain English
- Mark each `[ ]` checkbox in Notion as you go
- Don't rush. Depth is the goal, not speed.

---

---

# PART 1 — THE ENGINE ROOM

## _How JavaScript actually runs_

---

## Section 1 — JavaScript Runtime & Engine Internals

---

### 1.1 What is JavaScript?

- **Explanation:** JavaScript is a **single-threaded, interpreted (JIT-compiled), dynamically-typed** language with first-class functions. It runs inside a **host environment** (browser, Node.js) that provides APIs the language itself doesn't include.
- **How it works internally:** Raw `.js` source code is fed to an engine (e.g., V8). The engine tokenizes → parses → generates an AST → compiles to bytecode → optionally optimizes to machine code via JIT.
- **Why it works this way:** JavaScript was designed in 10 days for the web. Its single-threaded nature was a deliberate simplicity choice. JIT compilation was added later for performance.
- **Exercises:**
  - [ ] Draw the journey of a `.js` file from source code to execution in V8.
  - [ ] Write a tiny script and look at its AST on [astexplorer.net](https://astexplorer.net).
- **Mistakes:** Confusing the JS language with the JS runtime. `setTimeout`, `fetch`, and `DOM` are NOT JavaScript — they're host APIs.
- **Related:** V8 Engine, JIT Compilation, Host Environments

---

### 1.2 The V8 Engine Pipeline

- **Explanation:** V8 is Google's open-source JS engine used in Chrome and Node.js. It converts JS to machine code without an intermediate bytecode interpreter (since 2017, it uses **Ignition** + **TurboFan**).
- **How it works internally:**
  1. **Parser** → creates an AST from source
  2. **Ignition** (interpreter) → converts AST to bytecode and executes it
  3. **TurboFan** (optimizing compiler) → identifies "hot" functions (called frequently), re-compiles them to optimized machine code
  4. **Deoptimization** → if assumptions break (e.g., a variable changes type), TurboFan throws the optimized code away and falls back to Ignition
- **Why it works this way:** Parsing and compiling everything up front is too slow for startup. JIT gives you the best of both worlds — fast startup + fast hot-path execution.
- **Exercises:**
  - [ ] Write a loop that adds numbers — then change the type mid-loop. Use `--trace-opt` in Node.js to see deoptimization happen.
  - [ ] Benchmark a monomorphic vs polymorphic function call 10 million times.
- **Mistakes:** Assuming JS is "just interpreted." Modern JS is heavily optimized machine code for hot paths.
- **Related:** JIT Compilation, Hidden Classes, Inline Caching

---

### 1.3 Hidden Classes & Inline Caching

- **Explanation:** V8 creates invisible **hidden classes** (similar to C++ structs) for objects to make property access faster. **Inline caches (ICs)** remember the shape of objects at call sites.
- **How it works internally:** When you create `{ x: 1 }`, V8 assigns a hidden class C0. Adding `y` transitions to C1. If two objects share the same properties in the same order, they share the same hidden class → V8 can optimize lookups.
- **Why it works this way:** Dynamic property access in interpreted code is slow. Hidden classes allow V8 to treat dynamic objects like static structs internally.
- **Exercises:**
  - [ ] Create 100k objects by adding properties in **different orders** vs the same order. Benchmark the lookup speed difference.
  - [ ] Read: [V8 blog on hidden classes](https://v8.dev/blog/fast-properties)
- **Mistakes:** Adding properties to objects dynamically after construction (breaks hidden class sharing). Deleting properties (`delete obj.x`) forces a transition to a "slow" dictionary mode.
- **Related:** Object shapes, Memory layout, Performance optimization

---

### 1.4 Memory Management & Garbage Collection

- **Explanation:** V8 uses a **generational garbage collector**. Memory is split into **Young Generation** (short-lived objects) and **Old Generation** (long-lived objects).
- **How it works internally:**
  - **Young Gen** uses **Scavenge** (copy collector) — fast, runs frequently, survivors are promoted to Old Gen
  - **Old Gen** uses **Mark-Sweep + Mark-Compact** — slower, runs less often
  - **Incremental marking** pauses execution in small chunks to avoid long GC pauses
  - Objects become garbage when no references point to them (reachability from roots)
- **Why it works this way:** Most objects die young (empirical observation). Separating generations lets the GC be aggressive on new allocations without scanning everything.
- **Exercises:**
  - [ ] Create a memory leak intentionally: store DOM nodes in a global Map, remove nodes from DOM, never clear the Map. Confirm leak in Chrome DevTools Memory tab.
  - [ ] Fix the leak. Document the fix.
- **Mistakes:**
  - Closures holding references to large objects that are no longer needed
  - Forgotten `setInterval` callbacks
  - Detached DOM nodes stored in JS variables
- **Related:** WeakMap, WeakRef, WeakSet, Closures, Event Listeners

---

---

## Section 2 — Execution Context & The Call Stack

---

### 2.1 Execution Context

- **Explanation:** Every time JS runs code, it creates an **Execution Context (EC)** — a container that holds everything needed to execute that code: variable bindings, `this`, outer scope reference.
- **How it works internally:** There are two types:
  - **Global EC** — created once on startup. In browsers, `this === window`. In Node, `this === module.exports`.
  - **Function EC** — created every time a function is called. Contains:
    - **Variable Environment** (var declarations, function declarations)
    - **Lexical Environment** (let/const bindings + outer reference)
    - **`this` binding**
  - Creation happens in two phases:
    1. **Creation Phase** — memory allocated for vars (set to `undefined`), functions fully hoisted
    2. **Execution Phase** — code runs line by line
- **Why it works this way:** JavaScript needed a structured way to handle nested function calls, scope, and `this`. ECs provide a clean isolation unit.
- **Exercises:**
  - [ ] Draw an EC diagram for this code:
    ```js
    var x = 10
    function outer() {
      var y = 20
      function inner() {
        console.log(x + y)
      }
      inner()
    }
    outer()
    ```
  - [ ] Identify: how many ECs are created? What's in each one?
- **Mistakes:** Thinking `let`/`const` are hoisted the same way as `var`. They ARE hoisted (into the EC) but not initialized → **Temporal Dead Zone (TDZ)**.
- **Related:** Hoisting, Scope Chain, Lexical Environment, TDZ

---

### 2.2 The Call Stack

- **Explanation:** The **call stack** is a LIFO data structure that tracks the currently executing EC. When a function is called, its EC is pushed. When it returns, it's popped.
- **How it works internally:** The JS engine has one call stack (single-threaded). A stack frame contains the EC for that function call, including the return address, local variables, and arguments.
- **Why it works this way:** LIFO perfectly models nested function calls — you always finish the most-recently-called function before resuming the caller.
- **Exercises:**
  - [ ] Trigger a `RangeError: Maximum call stack size exceeded`. Explain exactly why it happens.
  - [ ] Trace the call stack manually for a recursive fibonacci(4). Draw each push/pop.
- **Mistakes:** Infinite recursion without a base case. Not understanding that async callbacks don't stack directly — they re-enter the call stack fresh from the event loop.
- **Related:** Event Loop, Recursion, Stack Overflow, Tail Call Optimization

---

### 2.3 Hoisting (Deep Dive)

- **Explanation:** During the **Creation Phase** of an EC, variable and function declarations are moved to the top of their scope _in memory_. Only declarations are hoisted, not initializations.
- **How it works internally:**
  - `var` → hoisted and initialized to `undefined`
  - `function` declarations → hoisted entirely (name + body)
  - `let`/`const` → hoisted but NOT initialized → accessing them before declaration throws `ReferenceError` (TDZ)
  - `class` → like `let`, in TDZ until declaration
- **Why it works this way:** Original JS design allowed `var` anywhere in a function — hoisting was the engine's way of making that "work." `let`/`const` were designed to be safer, hence TDZ.
- **Exercises:**
  - [ ] Predict the output of 10 hoisting puzzles (write them yourself first).
  - [ ] Explain why `typeof undeclaredVar` doesn't throw but `typeof tdzVar` does (where `tdzVar` is declared with `let` below).
- **Mistakes:** Assuming `let`/`const` aren't hoisted at all. Mixing `var` and `let` in loops. Relying on function hoisting across different `<script>` tags.
- **Related:** Execution Context, TDZ, Scope

---

### 2.4 The Temporal Dead Zone (TDZ)

- **Explanation:** The TDZ is the period between entering scope and the actual declaration line for `let`/`const`/`class`. Any access during this window throws a `ReferenceError`.
- **How it works internally:** V8 allocates space in the Lexical Environment for `let`/`const` during the creation phase but marks the binding as **uninitialized**. Attempting to read an uninitialized binding triggers a runtime check that throws.
- **Why it works this way:** Intentional design to catch bugs where variables are used before they make logical sense. Forces temporal ordering in code.
- **Exercises:**
  - [ ] Write a function that demonstrates TDZ in a `switch` statement (a classic gotcha).
  - [ ] Explain what happens with `typeof` in TDZ vs. an undeclared variable.
- **Mistakes:** Assuming `const x = x + 1` works at the top of a block. Expecting TDZ to not apply inside functions that are defined before the declaration.
- **Related:** Hoisting, let/const, Execution Context

---

---

## Section 3 — Scope, Lexical Environment & Closures

---

### 3.1 Scope & Scope Chain

- **Explanation:** **Scope** is the region of code where a variable is accessible. JS uses **lexical scoping** — scope is determined at author-time (where you _write_ the code), not at runtime.
- **How it works internally:** Each EC has a **Lexical Environment** with an **outer reference** pointing to the parent scope's environment. Variable lookup traverses this chain until found or `ReferenceError` is thrown (scope chain).
- **Why it works this way:** Lexical scope is predictable — you can determine a variable's scope by reading the source code without running it. This enables closures.
- **Exercises:**
  - [ ] Draw the scope chain for 3 levels of nested functions.
  - [ ] Explain why a variable declared in an `if` block with `var` leaks out of the block.
- **Mistakes:** Assuming block scope with `var`. Not understanding that arrow functions don't create their own scope for `this` (but do create lexical scope for variables).
- **Related:** Closures, Hoisting, Block Scope, `this`

---

### 3.2 Block Scope vs. Function Scope vs. Module Scope

- **Explanation:**
  - **Function scope** (`var`): accessible anywhere inside the function
  - **Block scope** (`let`/`const`): accessible only inside `{}` where declared
  - **Module scope**: variables at the top level of a module are NOT global — they're scoped to that module
- **How it works internally:** A new Lexical Environment is created for each block `{}` when `let`/`const` are used. `var` bindings go directly to the nearest function's Variable Environment.
- **Why it works this way:** `var`'s function-scoping was the original design. Block-scoping was added in ES6 to fix confusing bugs (e.g., `var` in loops).
- **Exercises:**
  - [ ] Classic bug: `for (var i = 0; i < 5; i++) { setTimeout(() => console.log(i)) }` — explain the output, then fix it 3 ways: `let`, IIFE, `bind`.
  - [ ] Create a module and confirm its top-level variables are not on `window`.
- **Mistakes:** Using `var` inside `for` loops with async code. Not realizing `let` in a `switch` without braces shares one block.
- **Related:** Closures, IIFE, Modules, Hoisting

---

### 3.3 Closures (Deep Dive)

- **Explanation:** A **closure** is the combination of a function and its **lexical environment** (the scope in which it was defined). The function retains access to variables from its outer scope even after the outer function has returned.
- **How it works internally:** When a function is created, V8 captures a reference to its surrounding Lexical Environment. As long as the inner function exists, the outer environment's variables won't be garbage collected — they're kept alive by the closure reference.
- **Why it works this way:** This is a direct consequence of lexical scoping + first-class functions. Functions carry their birth environment with them.
- **Exercises:**
  - [ ] Build a `counter()` factory using closures (private state).
  - [ ] Build a `memoize(fn)` function using closures to cache results.
  - [ ] Explain the memory implications: build a closure that traps a 10MB array. How do you prevent the leak?
  - [ ] Implement the **module pattern** using closures before ES6 modules existed.
- **Mistakes:**
  - Loop closures sharing a single `var` binding (the classic `i` problem)
  - Closures keeping large objects alive unexpectedly
  - Confusing closure with just "a function inside a function"
- **Related:** Scope Chain, Lexical Environment, Memory Management, Module Pattern, Garbage Collection

---

### 3.4 IIFE (Immediately Invoked Function Expression)

- **Explanation:** A function expression that is defined and immediately called. Historically used to create isolated scopes before modules.
- **How it works internally:** Creates a new function EC, executes it, then the EC is popped. All vars inside are scoped to that function — they don't pollute the outer/global scope.
- **Why it works this way:** Before `let`/`const` and ES Modules, IIFE was the primary tool for encapsulation in JS.
- **Exercises:**
  - [ ] Refactor a script that uses global variables to use an IIFE instead.
  - [ ] Show why `(function(){})()` works but `function(){}()` doesn't.
- **Mistakes:** Using IIFEs unnecessarily in modern code (modules are better). Not understanding that arrow IIFEs behave differently for `this`.
- **Related:** Closures, Scope, Module Pattern, ES Modules

---

---

# PART 2 — THE LANGUAGE CORE

## _Types, Objects, Functions — understood at the spec level_

---

## Section 4 — Types & Type System

---

### 4.1 Primitive Types (Deep Dive)

- **Explanation:** JS has 7 primitive types: `undefined`, `null`, `boolean`, `number`, `bigint`, `string`, `symbol`. Primitives are **immutable** and stored **by value**.
- **How it works internally:**
  - Primitives live on the **stack** (or are inlined in the engine's representation)
  - When you do `let a = "hello"; let b = a`, `b` gets a copy of the value
  - String primitives are **interned** in V8 — identical strings often share the same memory
- **Why it works this way:** Primitives are small and fixed-size — copying them is cheap. Objects are large and variable — copying would be expensive, so they use references.
- **Exercises:**
  - [ ] Prove immutability: `let s = "hello"; s[0] = "H"; console.log(s)` — explain the result.
  - [ ] Demonstrate all 7 falsy values in JS (there are exactly 7).
  - [ ] Write a function that reliably identifies all 7 primitive types.
- **Mistakes:** `typeof null === "object"` — this is a historical bug, `null` is NOT an object. `NaN !== NaN` — use `Number.isNaN()`.
- **Related:** Type Coercion, `typeof`, Autoboxing, `===` vs `==`

---

### 4.2 Type Coercion (The Full Picture)

- **Explanation:** JS automatically converts values from one type to another. This is called **implicit coercion** (explicit is manual: `Number("3")`). Understanding coercion means understanding the abstract operations in the spec: `ToPrimitive`, `ToNumber`, `ToString`, `ToBoolean`.
- **How it works internally:**
  - `ToPrimitive(obj)` → calls `[Symbol.toPrimitive]()` → falls back to `.valueOf()` → falls back to `.toString()`
  - `+` with a string → string concatenation (calls `ToString` on the other operand)
  - `==` (loose equality) → follows a complex algorithm: type checks → coerce → compare
- **Why it works this way:** Designed for developer convenience (forgiving language for beginners). Most senior devs now consider implicit coercion a footgun.
- **Exercises:**
  - [ ] Predict the output (without running): `[] + []`, `[] + {}`, `{} + []`, `"5" - 3`, `"5" + 3`, `true + true`, `null + 1`, `undefined + 1`.
  - [ ] Implement your own `looslyEquals(a, b)` based on the spec algorithm.
- **Mistakes:** Using `==` instead of `===` without knowing the coercion rules. Assuming `Boolean([]) === false` — it's `true` (all objects are truthy).
- **Related:** Primitives, `Symbol.toPrimitive`, Equality, ToPrimitive spec

---

### 4.3 `null` vs `undefined`

- **Explanation:** `undefined` means a variable was declared but never assigned. `null` means an intentional absence of a value (you explicitly set it).
- **How it works internally:** `undefined` is the engine's default uninitialized value. `null` is a programmer-supplied sentinel. Both are falsy. `typeof undefined === "undefined"`, `typeof null === "object"` (bug).
- **Exercises:**
  - [ ] List 5 ways `undefined` appears naturally (without you writing `= undefined`).
  - [ ] Build a safe deep-get utility: `get(obj, 'a.b.c', defaultValue)` that handles both.
- **Mistakes:** Using `== null` (loose) intentionally to catch both `null` and `undefined` — valid trick, but document it. Assuming function params that aren't passed are `null` — they're `undefined`.
- **Related:** Type Coercion, Optional Chaining, Default Parameters

---

### 4.4 Symbols

- **Explanation:** `Symbol()` creates a **guaranteed-unique** primitive. Used for unique object keys, custom iteration behavior, and metaprogramming hooks.
- **How it works internally:** Each `Symbol()` call allocates a unique internal ID. Two calls with the same description are NOT equal: `Symbol('x') !== Symbol('x')`. `Symbol.for('key')` uses a global registry for shared symbols.
- **Why it works this way:** Before Symbols, all object keys were strings — no way to add a "private" or "special" key without risking collision. Symbols solve this for both user code and the spec itself (well-known Symbols like `Symbol.iterator`).
- **Exercises:**
  - [ ] Use `Symbol` to create non-enumerable pseudo-private properties on an object.
  - [ ] Implement a custom iterator using `Symbol.iterator`.
  - [ ] Override type coercion using `Symbol.toPrimitive`.
- **Mistakes:** Thinking Symbols are truly private — they can be retrieved via `Object.getOwnPropertySymbols()`. Forgetting that Symbols don't show up in `JSON.stringify`.
- **Related:** Iterators, Generators, Proxy, Well-known Symbols

---

### 4.5 BigInt

- **Explanation:** `BigInt` allows integers beyond `Number.MAX_SAFE_INTEGER` (2^53 - 1). Declared with `n` suffix: `9007199254740991n`.
- **How it works internally:** BigInt values are not stored in floating-point. They use arbitrary-precision integer arithmetic (variable memory based on size). Cannot be mixed with regular `Number` in operations.
- **Exercises:**
  - [ ] Reproduce a precision bug with regular `Number` (e.g., computing factorials past 20), then fix it with `BigInt`.
- **Mistakes:** Mixing BigInt and Number (`1n + 1` throws). Using BigInt for things that don't need arbitrary precision (slower than Number).
- **Related:** Number type, floating-point, precision errors

---

---

## Section 5 — Objects & Prototypes

---

### 5.1 Objects (Internals)

- **Explanation:** Everything that's not a primitive is an object. Objects are dynamic collections of properties. Properties have **descriptors**: `value`, `writable`, `enumerable`, `configurable`.
- **How it works internally:** V8 represents objects as structs with hidden classes. Properties can be stored in:
  - **Fast properties** (struct-like, offset-based access — very fast)
  - **Slow properties** (hash map / dictionary mode — used when too many dynamic changes occur)
- **Why it works this way:** The common case (predictable shape) is optimized heavily. Dictionary mode is the fallback for dynamic, unpredictable objects.
- **Exercises:**
  - [ ] Use `Object.getOwnPropertyDescriptor()` to inspect a property descriptor.
  - [ ] Make a property read-only, non-enumerable, and non-configurable. Try to violate each constraint.
  - [ ] Implement a "freezeDeep" function that recursively freezes an object.
- **Mistakes:** Assuming all properties are the same. Mutating `Object.freeze`'d nested objects (shallow freeze).
- **Related:** Property Descriptors, `defineProperty`, Hidden Classes, `Proxy`

---

### 5.2 The Prototype Chain

- **Explanation:** Every JS object has an internal `[[Prototype]]` slot that points to another object (its prototype). Property lookup traverses this chain until found or `null` is reached.
- **How it works internally:** When you access `obj.prop`, the engine:
  1. Checks `obj`'s own properties
  2. If not found, follows `obj.__proto__` (the `[[Prototype]]`)
  3. Continues up the chain
  4. Returns `undefined` if chain ends at `null`
- **Why it works this way:** Prototype-based inheritance is more flexible than class-based. Objects delegate to other objects rather than copying behavior.
- **Exercises:**
  - [ ] Create a prototype chain 4 levels deep manually using `Object.create()`. Trace property lookup at each level.
  - [ ] Prove that all arrays share methods via `Array.prototype` (don't copy).
  - [ ] Override a prototype method on a single instance (shadow it).
- **Mistakes:** Mutating `Array.prototype` or `Object.prototype` (affects all objects — library authors beware). Confusing `[[Prototype]]` with `.prototype` (the latter is only on constructor functions).
- **Related:** `Object.create`, Constructor Functions, Classes, Prototype Pollution

---

### 5.3 `Object.create`, Constructor Functions & `new`

- **Explanation:** Three ways to set up prototype chains: `Object.create(proto)`, constructor functions with `new`, and ES6 classes.
- **How it works internally:** When `new Foo()` is called:
  1. A new empty object is created
  2. Its `[[Prototype]]` is set to `Foo.prototype`
  3. `Foo` is called with `this` = the new object
  4. If `Foo` doesn't return an object, the new object is returned
- **Why it works this way:** `new` automates the pattern of creating objects linked to a shared prototype.
- **Exercises:**
  - [ ] Implement your own `myNew(Constructor, ...args)` function from scratch.
  - [ ] Create an inheritance chain with constructor functions (before ES6 classes) — understand why it's painful.
  - [ ] Rewrite the same pattern using `Object.create` to understand the mechanism.
- **Mistakes:** Forgetting `new` (then `this` is the global object or `undefined` in strict mode). Putting methods on the constructor function body instead of `.prototype` (creates new function objects per instance).
- **Related:** `this`, Classes, Prototype Chain

---

### 5.4 ES6 Classes (The Real Story)

- **Explanation:** ES6 `class` syntax is **syntactic sugar** over prototype-based inheritance. It does NOT introduce a new object model — it just makes it look like traditional OOP.
- **How it works internally:** `class Foo {}` creates a constructor function `Foo`. Methods defined in the class body go on `Foo.prototype`. `extends` sets up the prototype chain by calling `Object.setPrototypeOf(Child.prototype, Parent.prototype)`. `super()` calls the parent constructor.
- **Why it works this way:** Familiarity for developers coming from Java/C#. Cleaner syntax. But the underlying mechanics are identical to prototype chains.
- **Exercises:**
  - [ ] Desugar a class with inheritance manually into constructor functions + `Object.create`. Verify identical behavior.
  - [ ] Implement **private fields** (`#field`) and understand how they differ from convention-private (`_field`).
  - [ ] Build: `Animal → Mammal → Dog` hierarchy. Add a `speak()` method that polymorphically changes per class.
- **Mistakes:** Thinking classes are "real" OOP like Java. Class bodies use strict mode automatically. Forgetting `super()` in a subclass constructor throws a `ReferenceError` before `this` is usable.
- **Related:** Prototype Chain, `Object.create`, `this`, Mixins

---

### 5.5 `this` — The Complete Guide

- **Explanation:** `this` is NOT lexically scoped — it depends on **how a function is called**, not where it's defined. (Exception: arrow functions, which capture `this` lexically.)
- **How it works internally:** The JS engine sets `this` based on the **call site** (where/how the function is invoked):
  1. **Default binding** — standalone call: `this === global` (or `undefined` in strict mode)
  2. **Implicit binding** — method call: `obj.fn()` → `this === obj`
  3. **Explicit binding** — `.call(ctx)`, `.apply(ctx)`, `.bind(ctx)` → `this === ctx`
  4. **`new` binding** — `new Foo()` → `this` = newly created object
  5. **Arrow functions** — no own `this`; inherits from enclosing lexical scope
  - Priority: `new` > explicit > implicit > default
- **Why it works this way:** `this` was designed for method-oriented programming where the calling object needs to be known. Arrow functions were added to fix the common pain of `this` inside callbacks.
- **Exercises:**
  - [ ] Write 10 code snippets that test all `this` binding rules. Predict the output before running.
  - [ ] Fix `this` loss in an event listener 3 ways: `.bind()`, arrow function, stored reference.
  - [ ] Implement your own `myBind(fn, ctx, ...partialArgs)` from scratch.
- **Mistakes:**
  - Using regular functions as callbacks where you expect `this` to be the class instance
  - Arrow functions as methods (they'll capture the outer `this`, not the object)
  - `this` inside a `setTimeout` callback (default binding)
- **Related:** Arrow Functions, `call`/`apply`/`bind`, Classes, Event Listeners

---

---

## Section 6 — Functions (The Deep Cut)

---

### 6.1 First-Class Functions

- **Explanation:** Functions in JS are first-class citizens — they can be stored in variables, passed as arguments, returned from other functions, and assigned properties.
- **How it works internally:** Functions are objects with an internal `[[Call]]` slot. They have `.prototype`, `.length` (arity), `.name`, and can have arbitrary properties added.
- **Exercises:**
  - [ ] Build a simple function composition utility: `compose(f, g)(x) = f(g(x))`.
  - [ ] Build `pipe(...fns)` — the left-to-right version.
- **Related:** Higher-Order Functions, Closures, Functional Programming

---

### 6.2 Arguments, Parameters & Rest/Spread

- **Explanation:** The `arguments` object (legacy) vs. rest parameters (`...args`). Spread (`...arr`) expands iterables. Default parameters have their own scope.
- **How it works internally:** `arguments` is an array-like object (not a real array) that captures all passed arguments. It's NOT available in arrow functions. Rest parameters are true arrays created at call time.
- **Exercises:**
  - [ ] Write `sum()` that accepts any number of arguments using both `arguments` and `...rest`.
  - [ ] Demonstrate a gotcha: default parameter expressions are evaluated at call time and have access to earlier parameters.
  - [ ] What does `function f(x = y, y = 1){}` produce? Why?
- **Mistakes:** Using `arguments` in arrow functions (it doesn't exist there). Treating rest parameters as `arguments` equivalents — they're different in behavior.
- **Related:** Arrow Functions, Closures, Spread Operator

---

### 6.3 Arrow Functions (The Full Picture)

- **Explanation:** Arrow functions are a shorthand for function expressions, but with key differences: no own `this`, no `arguments`, cannot be used as constructors (`new`), no `prototype` property.
- **How it works internally:** When an arrow function is created, V8 captures the `this` from the **surrounding lexical context** at creation time — no dynamic `this` lookup happens.
- **Exercises:**
  - [ ] Prove arrow functions can't be constructors: `new (() => {})()` → TypeError.
  - [ ] Build a class with a method that uses a callback — show the problem with regular functions and the fix with arrow functions.
- **Mistakes:** Using arrow functions as object methods. Using arrow functions as prototype methods. Expecting `arguments` to work inside arrow functions.
- **Related:** `this`, Regular Functions, Closures

---

### 6.4 Higher-Order Functions & Functional Patterns

- **Explanation:** Functions that take functions as arguments or return functions. The foundation of functional programming in JS.
- **How it works internally:** Since functions are first-class objects, passing them is just passing object references. No special machinery — it's all the same as passing any other value.
- **Exercises:**
  - [ ] Implement `map`, `filter`, `reduce` from scratch (without using the built-ins).
  - [ ] Implement `curry(fn)` — transforms `f(a, b, c)` into `f(a)(b)(c)`.
  - [ ] Implement `memoize(fn)` — caches results by argument.
  - [ ] Implement `once(fn)` — a function that can only be called once.
  - [ ] Implement `debounce(fn, delay)` and `throttle(fn, interval)`.
- **Mistakes:** Over-applying functional patterns where imperative code is clearer. Forgetting that `reduce` is the most powerful and can implement `map` and `filter`.
- **Related:** Closures, Currying, Composition, Array Methods

---

### 6.5 Pure Functions, Side Effects & Immutability

- **Explanation:** A **pure function** always returns the same output for the same input and has no side effects (no mutation, no I/O). Immutability means not modifying existing data — creating new data instead.
- **Why it works this way:** Pure functions are predictable, testable, and composable. Side effects are necessary but should be isolated and explicit.
- **Exercises:**
  - [ ] Audit 5 functions you've written — classify each as pure or impure. Refactor two impure ones.
  - [ ] Build an immutable update utility for nested objects without spreading 10 levels deep.
- **Mistakes:** Mutating function parameters (arrays/objects passed by reference). Treating purity as a religion — side effects are required for useful programs.
- **Related:** Closures, Functional Programming, State Management

---

---

# PART 3 — ASYNCHRONOUS JAVASCRIPT

## _The most misunderstood part of the language_

---

## Section 7 — The Event Loop

---

### 7.1 The Concurrency Model

- **Explanation:** JS is single-threaded but handles concurrency via the **event loop**. Non-blocking I/O is achieved by delegating work to the host environment (browser APIs / Node.js libuv) and getting callbacks when done.
- **How it works internally:**
  - **Call Stack** — executes synchronous code
  - **Web APIs / C++ APIs** — handle timers, fetch, DOM events (outside JS)
  - **Task Queue (Macrotask Queue)** — `setTimeout`, `setInterval`, I/O callbacks queue here
  - **Microtask Queue** — Promise `.then`, `queueMicrotask`, `MutationObserver` queue here
  - **Event Loop** — checks: "Is the call stack empty?" → drain the **entire microtask queue** → take **one** task from the task queue → repeat
- **Why it works this way:** This model allows JS to be non-blocking without threads. I/O doesn't freeze the UI because it's delegated and only re-enters JS when the call stack is free.
- **Exercises:**
  - [ ] Predict the exact output order for this snippet:
    ```js
    console.log(1)
    setTimeout(() => console.log(2), 0)
    Promise.resolve().then(() => console.log(3))
    queueMicrotask(() => console.log(4))
    console.log(5)
    ```
  - [ ] Build a visual mental model: draw the event loop for a `fetch()` call.
  - [ ] Explain why a `Promise` that resolves immediately still doesn't run synchronously.
- **Mistakes:** Thinking `setTimeout(fn, 0)` runs immediately. Not knowing that microtasks drain **completely** before the next macrotask — so infinite microtask recursion starves the render loop.
- **Related:** Promises, async/await, `queueMicrotask`, `requestAnimationFrame`

---

### 7.2 Task Queue vs. Microtask Queue

- **Explanation:** Microtasks (Promises, MutationObserver) have higher priority than macrotasks (setTimeout, setInterval, I/O). After every macrotask and after synchronous code, the **entire** microtask queue is drained before moving on.
- **How it works internally:** The event loop checks the microtask queue at a specific checkpoint (after each task, and between rendering frames). Each microtask can enqueue more microtasks — they all run before the next macrotask.
- **Exercises:**
  - [ ] Create a scenario where stacking microtasks delays a `setTimeout` callback measurably.
  - [ ] Explain: why does `await` in a loop not block rendering, but a tight synchronous loop does?
- **Mistakes:** Assuming all async code behaves the same. Using `Promise.resolve().then()` as a "zero delay" thinking it's like `setTimeout(fn, 0)` — it runs sooner.
- **Related:** Event Loop, Promises, `async/await`, `requestAnimationFrame`

---

---

## Section 8 — Callbacks, Promises, Async/Await

---

### 8.1 Callbacks & Callback Hell

- **Explanation:** A callback is a function passed as an argument to be executed later. The original async pattern in JS — before Promises. "Callback hell" = deeply nested callbacks with poor error handling.
- **How it works internally:** When an async operation completes, the host environment pushes the callback onto the task queue. The event loop picks it up when the stack is clear.
- **Exercises:**
  - [ ] Write a 4-level deep callback chain for: read file → parse JSON → fetch from API → write result to disk (simulated with `setTimeout`).
  - [ ] Identify the problems: error propagation, inversion of control.
- **Mistakes:** Not handling errors in every callback. Assuming callbacks run synchronously. Trust issues: third-party code calling your callback too early/late/multiple times.
- **Related:** Event Loop, Promises, Error Handling

---

### 8.2 Promises (Internals)

- **Explanation:** A Promise is an object representing the eventual completion or failure of an async operation. States: `pending` → `fulfilled` or `rejected` (terminal).
- **How it works internally:**
  - A Promise internally holds: `state`, `result`, and `callbacks` (arrays of `.then`/`.catch` handlers)
  - When `resolve(value)` is called: state → fulfilled, result = value, `.then` callbacks enqueued as microtasks
  - `.then()` returns a NEW Promise — this is how chaining works. The handler's return value becomes the next Promise's resolution value
  - If a handler throws, the next Promise rejects
- **Why it works this way:** Promises solve callback hell's two main problems: error propagation (via rejection chain) and inversion of control (you control `.then` — the async code just resolves/rejects).
- **Exercises:**
  - [ ] Implement a basic `MyPromise` class from scratch with `.then()`, `.catch()`, chaining, and async resolution.
  - [ ] Implement `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any` from scratch.
  - [ ] Create a `withTimeout(promise, ms)` utility that races a promise against a timeout.
- **Mistakes:**
  - Forgetting `return` inside `.then()` (breaks chaining — the next `.then` gets `undefined`)
  - Not catching errors (unhandled rejection warnings)
  - Constructing unnecessary `new Promise` wrappers around already-async functions (deferred anti-pattern)
- **Related:** Event Loop, async/await, Microtasks, Error Handling

---

### 8.3 `async`/`await` (The Real Picture)

- **Explanation:** `async`/`await` is syntactic sugar over Promises. An `async` function always returns a Promise. `await` pauses the execution of the `async` function (not the thread) and resumes it when the awaited Promise settles.
- **How it works internally:** The JS engine transforms `async` functions into state machines under the hood. Each `await` is a suspension point. When the Promise settles, the engine enqueues the continuation as a microtask, then resumes execution from the suspension point.
- **Why it works this way:** `async/await` makes async code read like synchronous code — dramatically reducing cognitive load compared to `.then()` chains.
- **Exercises:**
  - [ ] Take a complex `.then()` chain and rewrite it with `async/await`. Notice what becomes clearer.
  - [ ] Implement proper error handling with `try/catch` in async functions.
  - [ ] The parallel trap: what's wrong with this and how do you fix it?
    ```js
    const a = await fetchA()
    const b = await fetchB() // sequential! fetchB waits for fetchA
    ```
    Fix: `const [a, b] = await Promise.all([fetchA(), fetchB()])`.
  - [ ] Build `asyncPool(limit, tasks)` — run async tasks with limited concurrency.
- **Mistakes:**
  - Sequential `await` in a loop when operations could be parallel (`Promise.all`)
  - Forgetting that `await` in `forEach` doesn't work as expected — use `for...of`
  - Unhandled rejections from `async` functions not caught
- **Related:** Promises, Event Loop, Error Handling, Generators

---

### 8.4 Error Handling in Async Code

- **Explanation:** Unhandled Promise rejections are a serious issue (in Node.js, they crash the process since v15). Errors in async code need explicit handling.
- **Exercises:**
  - [ ] Build a `safeAsync(fn)` wrapper that catches and returns `[error, result]` tuples (Go-style error handling).
  - [ ] Write a global unhandled rejection handler for both browser and Node.js.
  - [ ] Build a retry utility: `withRetry(fn, maxRetries, delay)`.
- **Mistakes:** Empty `.catch(() => {})` that silently swallows errors. Not re-throwing errors when you can't handle them.
- **Related:** Promises, async/await, Error Types

---

---

## Section 9 — Generators & Iterators

---

### 9.1 Iterators & Iterables

- **Explanation:** An **iterable** is any object with a `[Symbol.iterator]()` method that returns an **iterator**. An **iterator** is an object with a `.next()` method that returns `{ value, done }`.
- **How it works internally:** `for...of`, spread (`...`), destructuring, and `Array.from` all use the iterator protocol. Strings, Arrays, Maps, Sets are built-in iterables.
- **Exercises:**
  - [ ] Make a plain object iterable by implementing `[Symbol.iterator]`.
  - [ ] Build a `range(start, end, step)` iterable.
  - [ ] Build an infinite sequence iterator (e.g., Fibonacci) that is lazily evaluated.
- **Mistakes:** Confusing `for...in` (enumerates keys) with `for...of` (uses iterator protocol).
- **Related:** Symbols, Generators, Destructuring, Spread

---

### 9.2 Generators

- **Explanation:** Generator functions (`function*`) produce iterators. They can `yield` multiple values lazily, suspending execution between each yield.
- **How it works internally:** Calling a generator function returns a generator object (iterator). Each call to `.next()` resumes the function from where it `yield`ed, running until the next `yield` or `return`. The generator's local state is preserved between calls.
- **Why it works this way:** Generators enable **cooperative multitasking** — manually managed coroutines. They were the foundation for how `async/await` was originally polyfilled (before native support).
- **Exercises:**
  - [ ] Implement an infinite ID generator: `function* idGen() { let id = 0; while(true) yield ++id; }`
  - [ ] Implement `take(n, iterable)` — get first n values from any iterable.
  - [ ] Implement a generator-based state machine (e.g., a traffic light).
  - [ ] Show how `yield*` delegates to another iterable.
- **Mistakes:** Forgetting generators are lazy — they don't run until `.next()` is called. Two-way communication: `generator.next(value)` sends `value` back as the result of `yield`.
- **Related:** Iterators, async/await, Coroutines, Symbols

---

---

# PART 4 — METAPROGRAMMING & ADVANCED PATTERNS

---

## Section 10 — Destructuring, Spread, Rest & Modern Syntax

---

### 10.1 Destructuring (Deep Dive)

- **Explanation:** Destructuring lets you unpack values from arrays or properties from objects into distinct variables. It uses the iterator protocol for arrays.
- **How it works internally:** Array destructuring calls `[Symbol.iterator]()` on the right-hand side. Object destructuring does property access. It's syntactic sugar — no new VM feature.
- **Exercises:**
  - [ ] Nested destructuring with defaults: `const { a: { b = 10 } = {} } = obj`.
  - [ ] Swap two variables without a temp variable using array destructuring.
  - [ ] Destructure a function's options object with defaults (common API pattern).
  - [ ] Combined rest destructuring: `const [first, ...rest] = arr`.
- **Mistakes:** Destructuring `null` or `undefined` throws — always have a fallback or check. Object destructuring with renamed variables vs. defaults syntax confusion.
- **Related:** Spread/Rest, Default Parameters, Iterators

---

### 10.2 Tagged Template Literals

- **Explanation:** Template literals with a tag function: `tag\`hello ${name}\``— calls`tag(strings, ...values)`where`strings` is an array of literal parts.
- **Exercises:**
  - [ ] Build a `highlight` tag that wraps all interpolated values in `<strong>` tags.
  - [ ] Build a `sql` tag that safely escapes values (parameterized queries concept).
- **Related:** Template Literals, XSS Prevention, DSLs

---

### 10.3 Optional Chaining & Nullish Coalescing

- **Explanation:** `?.` short-circuits to `undefined` if left side is `null`/`undefined`. `??` returns right side only if left is `null`/`undefined` (not other falsy values — unlike `||`).
- **How it works internally:** `a?.b` desugars to `a == null ? undefined : a.b`. `a ?? b` desugars to `a !== null && a !== undefined ? a : b`.
- **Exercises:**
  - [ ] Rewrite legacy `obj && obj.a && obj.a.b` chains using `?.`.
  - [ ] Show the difference: `0 || 'default'` vs `0 ?? 'default'`. (First returns 'default', second returns 0.)
- **Mistakes:** Using `||` for defaults when `0` or `""` are valid values — use `??` instead.
- **Related:** Type Coercion, null/undefined, Error Handling

---

---

## Section 11 — Proxy & Reflect

---

### 11.1 Proxy

- **Explanation:** `Proxy` wraps an object and intercepts fundamental operations (get, set, delete, call, etc.) via **traps**. Enables meta-programming.
- **How it works internally:** When you access a property on a Proxy, the engine calls the corresponding trap (if defined) instead of the default behavior. `Reflect` provides the default implementations.
- **Exercises:**
  - [ ] Build a validation proxy: intercept `set` and throw if the value doesn't match a schema.
  - [ ] Build a logging proxy that logs every property access.
  - [ ] Build an observable object using Proxy (foundation of Vue 3's reactivity system).
  - [ ] Build a `readonly(obj)` utility using Proxy.
- **Mistakes:** Forgetting to use `Reflect` in traps (you need to call the default behavior or things break). Proxies have performance overhead — don't use them in hot paths.
- **Related:** Reflect, Symbols, Reactivity, Meta-programming

---

### 11.2 Reflect

- **Explanation:** `Reflect` is a built-in object with static methods mirroring all Proxy traps. It provides the default behavior for each operation.
- **Exercises:**
  - [ ] Use `Reflect.ownKeys(obj)` — why is it more complete than `Object.keys()`?
  - [ ] Implement a deep observable using Proxy + Reflect.
- **Related:** Proxy, Object internals

---

---

## Section 12 — Modules

---

### 12.1 ES Modules (ESM) — Internals

- **Explanation:** ES Modules (`import`/`export`) are a static, file-based module system. Unlike CommonJS (`require`), they are **statically analyzable** (imports/exports are determined at parse time, not runtime).
- **How it works internally:**
  1. **Parse** — engine parses file, finds all `import`/`export` statements
  2. **Instantiate** — for each module, creates a **module record** with live bindings for all exports
  3. **Evaluate** — runs the module code top to bottom; bindings get their values
  - `import` creates **live bindings** — not copies. If the exporting module updates an exported variable, the importing module sees the new value.
- **Why it works this way:** Static analysis enables tree-shaking, circular dependency detection, and build-time optimizations.
- **Exercises:**
  - [ ] Prove live bindings: export a counter variable, increment it via an exported function, observe the change in the importing module.
  - [ ] Set up a circular dependency between two modules. Trace what happens.
  - [ ] Configure `type: "module"` in a Node.js project and convert a CommonJS codebase.
- **Mistakes:** Using `import` statements conditionally (SyntaxError — they must be top-level). Mixing ESM and CJS carelessly in Node.js. Forgetting that `import()` (dynamic) returns a Promise.
- **Related:** CommonJS, Tree Shaking, Bundlers, Circular Dependencies

---

### 12.2 Dynamic `import()`

- **Explanation:** `import()` is an async function-like expression that loads a module on demand. Returns a Promise.
- **Exercises:**
  - [ ] Implement code splitting: only load a heavy module when a button is clicked.
  - [ ] Build a simple plugin system using dynamic imports.
- **Related:** ESM, Code Splitting, Lazy Loading, Bundlers

---

### 12.3 CommonJS vs ESM

| Feature  | CommonJS                     | ESM                       |
| -------- | ---------------------------- | ------------------------- |
| Syntax   | `require` / `module.exports` | `import` / `export`       |
| Loading  | Synchronous                  | Asynchronous              |
| Bindings | Copies values                | Live bindings             |
| Analysis | Runtime                      | Static (parse time)       |
| Node.js  | Default (legacy)             | Opt-in (`type: "module"`) |

---

---

## Section 13 — Error Handling & Debugging

---

### 13.1 Error Types & Custom Errors

- **Explanation:** Built-in error types: `Error`, `TypeError`, `ReferenceError`, `SyntaxError`, `RangeError`, `URIError`, `EvalError`. You can extend `Error` for domain-specific errors.
- **Exercises:**
  - [ ] Create a custom error hierarchy: `AppError → NetworkError → TimeoutError`.
  - [ ] Implement `instanceof` checking for your custom errors — test it through a Promise chain.
- **Mistakes:** `throw "string"` — don't throw non-Error objects (lose stack trace). Swallowing errors in catch blocks.
- **Related:** Error Handling, Promises, Debugging

---

### 13.2 Debugging Mindset & DevTools

- **Explanation:** Debugging is a skill, not a talent. It requires forming hypotheses, isolating variables, and proving/disproving via the smallest possible test case.
- **How it works internally:** Chrome DevTools exposes V8's internals — breakpoints, call stack inspection, scope chain visualization, memory profiling.
- **Exercises:**
  - [ ] Use conditional breakpoints to stop only on the 500th iteration of a loop.
  - [ ] Use the Performance tab to identify a rendering bottleneck.
  - [ ] Use the Memory tab to confirm a memory leak exists (take heap snapshots before/after).
  - [ ] Use `console.table`, `console.group`, `console.time`, `console.trace` — learn them all.
- **Mistakes:** `console.log` as your only debugging tool. Not reading stack traces carefully — the answer is usually in the first 3 lines.
- **Related:** Performance, Memory Management, Error Handling

---

---

# PART 5 — MODERN JAVASCRIPT & ECOSYSTEM

---

## Section 14 — ES6+ Feature Mastery

---

### 14.1 WeakMap, WeakSet, WeakRef

- **Explanation:** `WeakMap` / `WeakSet` hold **weak references** — they don't prevent garbage collection of their keys. `WeakRef` is an explicit weak reference to an object.
- **How it works internally:** If the only reference to an object is in a WeakMap key, the GC can collect it — the WeakMap entry will automatically disappear.
- **Exercises:**
  - [ ] Implement a "private data per instance" pattern using `WeakMap` (without the closure overhead per instance).
  - [ ] Build a cache that doesn't cause memory leaks using `WeakMap`.
- **Mistakes:** Using WeakMap when you need to iterate over keys (WeakMap isn't iterable by design — that would require strong references).
- **Related:** Memory Management, Garbage Collection, Closures, Map/Set

---

### 14.2 Map & Set vs Object & Array

- **Explanation:** `Map` is a key-value store where keys can be **any type** (including objects). `Set` is a collection of **unique values**.
- **How it works internally:** `Map` uses a hash map internally (O(1) lookup). Unlike Objects, `Map` preserves insertion order and doesn't have prototype key conflicts.
- **Exercises:**
  - [ ] Show 3 cases where `Map` is better than `Object` as a data structure.
  - [ ] Implement a graph using `Map<node, Set<node>>`.
  - [ ] Count frequency of words in a string using `Map`.
- **Mistakes:** Using `{}` as a dictionary when keys might collide with Object prototype properties (e.g., `"constructor"`, `"toString"`).
- **Related:** Data Structures, WeakMap, Performance

---

### 14.3 Logical Assignment Operators

- **Explanation:** `&&=`, `||=`, `??=` — assign only if the condition is met.
  - `a ||= b` → `a = a || b` (assign b if a is falsy)
  - `a &&= b` → `a = a && b` (assign b if a is truthy)
  - `a ??= b` → `a = a ?? b` (assign b if a is null/undefined)
- **Exercises:**
  - [ ] Refactor 5 common patterns (`if (!config.timeout) config.timeout = 3000`) using these operators.
- **Related:** Nullish Coalescing, Short Circuit Evaluation

---

---

## Section 15 — Patterns & Architecture

---

### 15.1 Design Patterns in JavaScript

- **Explanation:** Classic GoF patterns adapted for JS. Not all patterns make sense in JS — some are made trivial by the language, others are unique to JS.

#### Patterns to master:

- **Module Pattern** — encapsulation via closures (pre-ESM)
- **Singleton** — `export` a single instance from a module
- **Observer/EventEmitter** — pub/sub for decoupled communication
- **Factory** — function that creates objects without `new`
- **Strategy** — swap algorithms at runtime via functions
- **Decorator** — wrap a function/object to add behavior (also: JS decorators proposal)
- **Proxy Pattern** — intercept operations (JS `Proxy` makes this native)
- **Mediator** — central hub for component communication
- **Command** — encapsulate operations as objects (useful for undo/redo)

- **Exercises:**
  - [ ] Build an EventEmitter from scratch: `on`, `off`, `emit`, `once`.
  - [ ] Build a middleware pipeline (like Express.js) from scratch.
  - [ ] Implement undo/redo using the Command pattern.
- **Mistakes:** Applying OOP patterns blindly where functional patterns are simpler. Not recognizing that modules in JS are already Singletons.
- **Related:** Closures, Modules, Prototypes, Functional Patterns

---

### 15.2 Functional Programming Patterns

- **Explanation:** FP in JS: pure functions, immutability, composition, currying, partial application, functors, monads (conceptually).
- **Exercises:**
  - [ ] Build a `Maybe` monad — an object that wraps a potentially null value and allows safe chaining.
  - [ ] Build a complete data transformation pipeline using only `map`, `filter`, `reduce`.
  - [ ] Implement `transducer` — a composable, efficient transformation that avoids intermediate arrays.
- **Related:** Higher-Order Functions, Pure Functions, Closures

---

### 15.3 Event-Driven Architecture

- **Explanation:** Decouple components using events. Rather than calling functions directly, components emit events that others listen to.
- **Exercises:**
  - [ ] Build a simple state management system (like a tiny Redux): `createStore(reducer)`, `dispatch(action)`, `subscribe(listener)`, `getState()`.
- **Related:** Observer Pattern, Closures, Async Patterns

---

---

## Section 16 — Browser APIs & DOM

---

### 16.1 DOM Manipulation (Beyond the Basics)

- **Explanation:** The DOM is a tree-structured representation of an HTML document. Operations on the DOM are expensive — every read/write can trigger **layout** (reflow) or **paint**.
- **How it works internally:** Accessing `offsetHeight`, `scrollTop`, etc. forces the browser to flush pending style calculations (forced synchronous layout — a performance killer).
- **Exercises:**
  - [ ] Build a virtual DOM diff utility (simplified — just key-based reconciliation).
  - [ ] Batch 1000 DOM insertions with `DocumentFragment` vs. direct insertion. Benchmark both.
  - [ ] Demonstrate forced synchronous layout and how to avoid it (read then write, not interleaved).
- **Mistakes:** Reading layout properties inside a loop that also writes styles. Not using `DocumentFragment` for bulk inserts.
- **Related:** Performance, Rendering Pipeline, requestAnimationFrame

---

### 16.2 Event Delegation & Bubbling

- **Explanation:** Events **bubble** up the DOM tree. **Event delegation** attaches one listener to a parent to handle events from many children.
- **How it works internally:** An event triggers at the target, bubbles up through ancestors to `window`. Delegation works by checking `event.target` in the parent listener.
- **Exercises:**
  - [ ] Build a dynamic list where items can be added/removed — handle all item clicks with ONE listener on the container.
  - [ ] Implement your own `on(eventType, selector, handler)` delegation utility.
- **Mistakes:** `event.stopPropagation()` — when used carelessly, breaks delegation and other listeners. Memory leaks from never removing event listeners.
- **Related:** DOM, Memory Management, Event Loop

---

### 16.3 Web APIs: Storage, Intersection Observer, MutationObserver

- **Explanation:**
  - `localStorage`/`sessionStorage`: synchronous, string-only storage
  - `IndexedDB`: async, structured data storage
  - `IntersectionObserver`: efficiently detects when elements enter/exit viewport
  - `MutationObserver`: watches for DOM changes
- **Exercises:**
  - [ ] Build a lazy-loading image implementation using `IntersectionObserver`.
  - [ ] Build a debounced auto-save using `localStorage` + `MutationObserver`.
- **Related:** Performance, DOM, Async APIs

---

---

## Section 17 — Performance Optimization

---

### 17.1 Rendering Pipeline

- **Explanation:** Browser rendering: JS → Style → Layout → Paint → Composite. JS changes that affect layout trigger the most expensive path (reflow). Changes to `transform`/`opacity` only trigger compositing (cheapest).
- **How it works internally:** Each frame the browser composites layers. GPU-accelerated properties (`transform`, `opacity`) live on their own compositor layer — changes skip Layout and Paint entirely.
- **Exercises:**
  - [ ] Use Chrome DevTools Performance tab to record a janky animation. Identify the bottleneck.
  - [ ] Fix: replace `left`/`top` animation with `transform: translate()`.
- **Mistakes:** Animating `width`, `height`, `top`, `left` — always triggers Layout. Not using `will-change` judiciously.
- **Related:** DOM, requestAnimationFrame, Web Workers

---

### 17.2 `requestAnimationFrame`

- **Explanation:** `rAF` schedules a callback before the next repaint. It's the correct tool for animations and visual updates.
- **How it works internally:** `rAF` callbacks run after macrotasks and microtasks have been processed, timed to the display's refresh rate (typically 60fps = ~16ms per frame).
- **Exercises:**
  - [ ] Implement a smooth animation loop using `rAF` with delta-time.
  - [ ] Implement `cancelAnimationFrame` cleanly (store the ID, cancel on unmount).
- **Related:** Event Loop, Rendering Pipeline, Performance

---

### 17.3 Web Workers

- **Explanation:** Web Workers run JS in a background thread, off the main thread. They communicate via `postMessage`. They can't access the DOM.
- **How it works internally:** Workers get their own JS engine instance with a separate heap. Communication is via structured clone (serialized data) — not shared memory (except `SharedArrayBuffer`).
- **Exercises:**
  - [ ] Move a CPU-intensive calculation (e.g., sorting 1M items) to a Web Worker. Prove the UI stays responsive.
  - [ ] Build a Worker pool for parallel tasks.
- **Mistakes:** Trying to pass DOM nodes to workers (they can't be structured cloned). Underusing workers for genuinely CPU-intensive tasks.
- **Related:** Rendering, Performance, Concurrency, `SharedArrayBuffer`

---

---

# PART 6 — PRODUCTION JAVASCRIPT

---

## Section 18 — Modern Tooling & Build Process

---

### 18.1 Bundlers (Conceptual)

- **Explanation:** Bundlers (Webpack, Rollup, Vite, esbuild) take your module graph and produce optimized bundles.
- **How it works internally:** Parse entry point → resolve imports → build dependency graph → transform (Babel, TypeScript) → optimize (minify, tree-shake) → emit.
- **Tree Shaking:** Only works with ESM (static analysis). Dead code (exports never imported) is eliminated.
- **Exercises:**
  - [ ] Configure Vite from scratch for a vanilla JS app.
  - [ ] Confirm tree-shaking: import only one function from a utility file, check the bundle size.
- **Related:** ESM, Code Splitting, Performance

---

### 18.2 Testing Mindset

- **Explanation:** Types of tests: Unit → Integration → E2E. For JS: Jest/Vitest for unit/integration, Playwright/Cypress for E2E.
- **Exercises:**
  - [ ] Write unit tests for your `memoize`, `curry`, and `EventEmitter` implementations.
  - [ ] Write an integration test for your mini Redux store.
  - [ ] Learn what to mock and what NOT to mock — mocking implementation details = brittle tests.
- **Related:** Design Patterns, Architecture, CI/CD

---

### 18.3 Code Quality & Architecture Thinking

- **Concepts:**
  - **SOLID principles** adapted for JS
  - **Separation of concerns**: UI logic ≠ business logic ≠ data fetching
  - **Dependency injection**: pass dependencies as arguments rather than importing globally
  - **Composition over inheritance**: prefer composing behaviors over class hierarchies
- **Exercises:**
  - [ ] Take a 200-line "God component/function" and refactor it into single-responsibility pieces.
  - [ ] Refactor direct `fetch` calls in business logic into injected data services (testable).
- **Related:** Design Patterns, Testing, Modules

---

---

# FINAL SECTION — ROADMAP COMPLETION

---

## 📋 Recommended Learning Order

```
1. Section 1  — JS Runtime & V8 Internals
2. Section 2  — Execution Context & Call Stack
3. Section 3  — Scope, Lexical Environment & Closures
4. Section 4  — Types & Type System
5. Section 5  — Objects & Prototypes
6. Section 6  — Functions (Deep Cut)
7. Section 7  — Event Loop
8. Section 8  — Callbacks, Promises, async/await
9. Section 9  — Generators & Iterators
10. Section 10 — Destructuring & Modern Syntax
11. Section 11 — Proxy & Reflect
12. Section 12 — Modules (ESM vs CJS)
13. Section 13 — Error Handling & Debugging
14. Section 14 — ES6+ Features
15. Section 15 — Patterns & Architecture
16. Section 16 — Browser APIs & DOM
17. Section 17 — Performance Optimization
18. Section 18 — Tooling & Production
```

---

## ✅ "You Are Ready for TypeScript When…"

- [ ] You can explain how JS's type coercion works and when it bites you
- [ ] You understand why `undefined` and `null` need separate type handling
- [ ] You've built non-trivial generic patterns using JS alone (factories, HOFs)
- [ ] You understand prototype chains and how TS `interface` maps onto them
- [ ] You've built and used ES modules confidently
- [ ] You understand `this` deeply enough to type bound functions correctly
- [ ] You've used `Symbol`, `Proxy`, `Reflect` — you'll recognize their TS types
- [ ] You understand structural typing intuitively (JS is already structurally typed)
- [ ] You can debug complex async flows without confusion
- [ ] You've written production-grade error handling patterns

---

## 🏗️ Mini Capstone Projects

These projects are designed to force mastery of multiple sections simultaneously:

### 1. 🔨 Build Your Own Promise (`MyPromise`)

**Covers:** Microtasks, Event Loop, Closures, Classes, Error Handling

- Implement: `resolve`, `reject`, `.then()`, `.catch()`, `.finally()`
- Implement: `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any`
- Make it pass the [Promises/A+ spec tests](https://github.com/promises-aplus/promises-tests)

---

### 2. 🔨 Reactive State Engine

**Covers:** Proxy, Observer Pattern, Closures, WeakMap, Dependency Tracking

- Build: `reactive(obj)` — any property access/mutation notifies subscribers
- Build: `watch(fn)` — auto-tracks which reactive properties it reads, re-runs when they change
- This is Vue 3's core reactivity system, simplified

---

### 3. 🔨 Async Task Scheduler

**Covers:** Event Loop, Promises, Generators, Queues, Concurrency

- Build: a task scheduler that runs async tasks with:
  - Priority levels
  - Concurrency limits
  - Retry logic
  - Cancellation support
  - Progress reporting

---

### 4. 🔨 Mini State Management Library (Redux-like)

**Covers:** Pure Functions, Closures, Observer Pattern, Immutability, Modules

- Build: `createStore(rootReducer, middleware[])`
- Implement: `dispatch`, `getState`, `subscribe`
- Implement: middleware chain (like `redux-thunk`)
- Build: a time-travel debugger (history of states, ability to jump to any state)

---

### 5. 🔨 Virtual DOM & Reconciler

**Covers:** DOM, Data Structures, Diff Algorithms, Performance

- Build: `createElement(type, props, ...children)` → vdom tree
- Build: `render(vdom, container)` → real DOM
- Build: `reconcile(oldVdom, newVdom, container)` → minimal DOM updates
- This is the simplified core of React's rendering model

---

### 6. 🔨 JavaScript Interpreter (Subset)

**Covers:** AST, Execution Context, Scope Chain, Closures — you build the engine

- Parse a subset of JS (numbers, variables, functions, closures, `if`)
- Build a tree-walk interpreter
- Implement scope chains, closures, and function calls in your interpreter
- This forces you to understand the runtime at an engineering level

---

## 🏁 Final Note

> **Depth compounds.** Every section here is connected to every other. The Event Loop makes more sense after you understand Closures. Promises make more sense after you understand Microtasks. V8 optimizations make more sense after you understand Hidden Classes.
>
> Work deliberately. Explain each concept back to yourself in plain English. Build the exercises. If you can build MyPromise, reactive(), and a mini Redux — you are not just a JavaScript developer. You understand the craft.
>
> **TypeScript will feel like putting a safety net under skills you already have.**
