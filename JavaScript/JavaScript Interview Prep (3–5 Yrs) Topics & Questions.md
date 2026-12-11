# JavaScript Interview Prep: Topics & Question List (3–5 Years / Senior)

*Questions and topics only, with no answers, so you can write and verify them yourself. ⭐ = very high chance of being asked at 3–5 years of experience. \[E\] / \[M\] / \[H\] = easy / medium / hard coding tasks.*

## How to use this list

- Suggested order: Theory (Part 1) → “X vs Y” rapid-fire (Part 2) → Definitions (Part 3) → Output-based (Part 4) → Code-writing (Part 5) → Machine coding (Part 6) → Senior discussion (Part 7).
- Theory items: answer aloud in under 60 seconds, then write a 10-line example from memory.
- Output-based items: predict on paper first, run it, then explain *why* using scope, coercion, `this` or event-loop rules.
- Code-writing items: time-box to 20–30 minutes, no autocomplete, then test edge cases.
- Machine coding items: 60–90 minutes each, first in vanilla JS, then in your framework (React) if the role needs it.
- At 3–5 years, interviewers expect more than “what”: they want “why”, trade-offs, edge cases and a real production example for each concept.

## Priority map (if time is short)

- **Theory:** closures, scope/hoisting/TDZ, `this` + `call`/`apply`/`bind`, prototypes and classes, event loop (microtask vs macrotask), Promises and async/await, event bubbling/capturing/delegation, shallow vs deep copy, type coercion and equality, debounce vs throttle, memory leaks and GC, ES6+ features, storage/CORS/XSS, browser rendering and performance.
- **Code:** polyfills (`bind`, `map`/`filter`/`reduce`, `Promise.all`), `debounce`/`throttle`, `curry`, `memoize`, `deepClone`, `flatten`, `once`, EventEmitter, LRU cache, promise pool/retry, `sum(1)(2)(3)`, array/object utilities.
- **Machine coding:** autocomplete, todo, accordion/tabs, star rating, modal, carousel, infinite scroll, nested comments, file explorer, progress bar, tic-tac-toe, toast, data table, OTP input, stopwatch.

## Part 1 — Theory, concepts and interview questions

### 1.1 Language fundamentals

- ⭐ What is JavaScript? Interpreted vs compiled vs JIT. How does V8 run your code (parse → AST → bytecode → optimized machine code)? [Answer](./Notes/1.1-Q1%20What%20is%20JavaScript%20-%20Interpreted%20vs%20compiled%20vs%20JIT%20-%20How%20does%20V8%20run%20your%20code.md)
- Engine vs runtime: V8, SpiderMonkey, JavaScriptCore; call stack, heap, Web APIs, task queues, event loop
- ⭐ Single-threaded, dynamically typed, weakly typed, prototype-based, multi-paradigm: what does each term mean? [Answer](./Notes/1.1-Q3%20Single-threaded%2C%20dynamically%20typed%2C%20weakly%20typed%2C%20prototype-based%2C%20multi-paradigm%20-%20what%20does%20each%20term%20mean.md)
- ECMAScript vs JavaScript; TC39 stages; transpiler vs polyfill
- ⭐ Strict mode: how to enable it and what changes (`this`, silent errors, implicit globals, duplicate parameters) [Answer](./Notes/1.1-Q4%20Strict%20mode%20-%20how%20to%20enable%20it%20and%20what%20changes%20%28this%2C%20silent%20errors%2C%20implicit%20globals%2C%20duplicate%20parameters%29.md)
- ⭐ Primitive vs reference types; pass by value vs pass by sharing; stack vs heap
- ⭐ All data types (Number, String, Boolean, `undefined`, `null`, Symbol, BigInt, Object); `typeof` quirks (`null`, `NaN`, functions, arrays, undeclared variables)
- ⭐ `null` vs `undefined` vs undeclared; `NaN`; `isNaN` vs `Number.isNaN`; reliable ways to check for array / object / null / NaN
- ⭐ Truthy vs falsy values (the full list); short-circuit evaluation; `||` vs `??`; logical assignment (`&&=`, `||=`, `??=`)
- ⭐ `==` vs `===` vs `Object.is`; the abstract equality algorithm; why `[] == ![]` is `true`
- ⭐ Type coercion: implicit vs explicit; ToPrimitive; `valueOf` / `toString` / `Symbol.toPrimitive`; rules of the `+` operator
- Number precision: `0.1 + 0.2`, `Number.EPSILON`, `MAX_SAFE_INTEGER`, BigInt, `-0`
- Wrapper objects and auto-boxing: `new String('a')` vs `'a'`; why primitives have methods
- Template literals, tagged templates, `String.raw`
- Operators worth knowing: comma, `void`, `in`, `delete`, `instanceof`, `typeof`, `**`, bitwise tricks, `?.`
- Automatic semicolon insertion (ASI) and the `return` + newline trap
- Why `eval`, `with` and `new Function` are discouraged

### 1.2 Variables, scope and hoisting

- ⭐ `var` vs `let` vs `const`: scope, hoisting, TDZ, redeclaration, reassignment, global object binding, loop behavior
- ⭐ Hoisting of variables, function declarations, function expressions, classes and imports: what is actually “moved”?
- ⭐ Temporal Dead Zone: definition, why it exists, `typeof` inside the TDZ
- ⭐ Scope types (global, function, block, module) and the scope chain; lexical vs dynamic scoping
- Variable shadowing and illegal shadowing (`let` over `var`)
- ⭐ Execution context: creation vs execution phase; variable environment, lexical environment, outer reference; global vs function context
- ⭐ Call stack; stack overflow; how recursion uses the stack
- ⭐ Is `const` immutable? `Object.freeze` vs `Object.seal` vs `Object.preventExtensions`; shallow vs deep freeze
- Implicit globals, `window` / `globalThis`, global namespace pollution
- ⭐ IIFE: what, why, and modern alternatives (block scope, modules)

### 1.3 Functions

- ⭐ First-class functions, higher-order functions, callbacks; pure vs impure; side effects
- ⭐ Function declaration vs expression vs arrow vs named function expression vs generator vs async function
- ⭐ Arrow vs regular functions: `this`, `arguments`, `new`, `prototype`, hoisting, use as methods
- ⭐ `arguments` object vs rest parameters; spread vs rest
- Default parameters: evaluation time, scope of defaults, `undefined` vs `null`
- `Function.length` and `Function.name`; function overloading in JS; function borrowing
- ⭐ Currying vs partial application, with use cases
- ⭐ Composition and pipe; point-free style
- ⭐ Memoization: how it works, when it hurts, cache invalidation
- ⭐ Recursion vs iteration; base case; stack limits; tail-call optimization (support status); trampolines
- Constructor functions: ⭐ what exactly does `new` do, step by step? `new.target`; returning objects/primitives from constructors
- Getters/setters; method chaining; fluent APIs
- Callback hell; inversion of control; error-first callbacks
- Idempotency and referential transparency

### 1.4 Closures

- ⭐ What is a closure? Explain it with a real example
- ⭐ Practical uses: data privacy, function factories, module pattern, `once`, `memoize`, `debounce`/`throttle`, currying, event handlers
- ⭐ The `var` + `setTimeout` loop problem and three ways to fix it
- ⭐ Closures and memory: when do they leak? How does the garbage collector treat captured variables?
- Do closures capture values or references? The stale-closure problem (React hooks)
- Lexical environment and `[[Environment]]`; closures inside async callbacks
- Drawbacks of closures and how to avoid unintended retention

### 1.5 `this`, `call`, `apply`, `bind`

- ⭐ How is `this` determined? Default, implicit, explicit, `new`, arrow (lexical); the precedence order
- ⭐ `this` in: global scope, function, method, nested function, callback, `setTimeout`, DOM event handler, class method, arrow in an object literal, strict mode, ES modules, Node
- ⭐ Losing `this` when a method is extracted; fixes: `bind`, arrow function, wrapper, class-field arrows
- ⭐ `call` vs `apply` vs `bind`: signatures, differences, use cases (borrowing methods, `Math.max.apply`, array-likes)
- Partial application with `bind`; binding an already-bound function; `bind` + `new`
- Why arrow functions cannot be re-bound
- `globalThis` vs `window` vs `self` vs `global`

### 1.6 Prototypes and inheritance

- ⭐ What is a prototype? `__proto__` vs `prototype` vs `[[Prototype]]` vs `Object.getPrototypeOf`
- ⭐ Prototype chain and property lookup; shadowing; where does the chain end?
- ⭐ Own vs inherited properties: `hasOwnProperty`, `Object.hasOwn`, `in`, `for...in` vs `Object.keys`
- ⭐ Methods on the prototype vs inside the constructor (memory and identity)
- ⭐ `Object.create` (including `Object.create(null)`); inheritance without classes
- Inheritance patterns: prototypal, constructor stealing, combination, parasitic, ES6 `extends`
- ⭐ ES6 classes: are they “just sugar”? `constructor`, `extends`, `super`, `static`, private `#fields`, getters/setters, class fields, static blocks, TDZ for classes
- ⭐ `instanceof`: how it works; `Symbol.hasInstance`; `isPrototypeOf`; pitfalls of the `constructor` property
- Method overriding and `super.method()`; why `super()` must run before `this`
- ⭐ Composition vs inheritance; mixins
- Extending built-ins (`Array`, `Error`); why modifying built-in prototypes is discouraged; polyfills
- Prototype pollution (security); cost of `Object.setPrototypeOf`; V8 hidden classes (awareness)

### 1.7 Objects, arrays and built-ins

- ⭐ Ways to create objects (literal, constructor, `Object.create`, class, factory)
- ⭐ Property descriptors: `writable`, `enumerable`, `configurable`; `Object.defineProperty`; getters/setters
- Property enumeration and ordering: `for...in`, `Object.keys/values/entries`, `Reflect.ownKeys`, symbol keys
- ⭐ Shallow vs deep copy: spread, `Object.assign`, `JSON.parse(JSON.stringify())`, `structuredClone`, lodash `cloneDeep`; limitations of each
- ⭐ Destructuring (nested, defaults, rename, rest, in parameters, swapping); spread/rest on objects and arrays
- ⭐ Optional chaining, nullish coalescing, computed keys, shorthand properties
- ⭐ Comparing two objects/arrays; deep equality
- ⭐ Mutating vs non-mutating array methods (`push`/`pop`/`shift`/`unshift`/`splice`/`sort`/`reverse`/`fill` vs `map`/`filter`/`slice`/`concat`/`flat`/`toSorted`/`toReversed`/`with`)
- ⭐ `map` vs `forEach` vs `filter` vs `reduce`; `find` vs `filter`; `some` vs `every`; `flat` vs `flatMap`; `includes` vs `indexOf`
- ⭐ `reduce` in depth: initial value, building objects, grouping, flattening, pipe/compose, sequencing promises
- `sort()`: default lexicographic order, comparator contract, stability, sorting objects/strings/dates
- Array-likes vs arrays; `Array.from`; sparse arrays/holes; manipulating `length`
- Strings: immutability; `slice` vs `substring` vs `substr`; `split`/`join`; `replace` vs `replaceAll`; Unicode and surrogate pairs; `normalize`; `localeCompare`
- Regex: flags, groups, named groups, lookahead/lookbehind, greedy vs lazy, `test` / `match` / `matchAll`, the `lastIndex` gotcha with the `g` flag
- Numbers and dates: `toFixed`, `parseInt` vs `parseFloat` vs `Number`; Date pitfalls (0-indexed months, time zones, parsing); `Intl.*`
- ⭐ JSON: what `stringify` drops or changes (`undefined`, functions, Symbols, `NaN`, `Date`, circular refs); `replacer`, `reviver`, `toJSON`
- ⭐ `Map` vs `Object`; `Set` vs `Array`; `WeakMap` / `WeakSet` / `WeakRef` / `FinalizationRegistry`: use cases and GC behavior
- Symbols and well-known symbols (`iterator`, `asyncIterator`, `toPrimitive`, `toStringTag`, `hasInstance`)
- ⭐ Proxy and Reflect: traps, use cases (validation, reactivity, logging, defaults), limitations
- Typed arrays, `ArrayBuffer`, `DataView`, `Blob`, `File` (awareness)

### 1.8 Iterators and generators

- ⭐ Iterable vs iterator protocol; `Symbol.iterator`; make a custom object iterable
- ⭐ `for...of` vs `for...in` vs `forEach` vs `for await...of`: which support `break`, `continue`, `await`?
- ⭐ Generators: `yield`, `return`, `throw`, two-way communication, lazy and infinite sequences, use cases
- Async iterators and async generators; streaming data
- How async/await relates to generators + promises
- Which language features rely on iteration (spread, destructuring, `Array.from`, `Map`/`Set` constructors)?

### 1.9 Asynchronous JavaScript (highest-weight topic)

- ⭐ Synchronous vs asynchronous; blocking vs non-blocking; concurrency vs parallelism
- ⭐ The event loop: call stack, Web APIs, task (macrotask) queue, microtask queue, render step. Explain it with an example
- ⭐ Microtasks vs macrotasks: which APIs go where (`then`, `queueMicrotask`, `MutationObserver` vs `setTimeout`, `setInterval`, I/O, UI events, `MessageChannel`)
- ⭐ Why does `setTimeout(fn, 0)` not run immediately? Timer clamping, drift, minimum delay; `setInterval` pitfalls vs recursive `setTimeout`
- Microtask starvation; blocking the main thread; chunking long tasks; `requestAnimationFrame` vs `setTimeout` vs `requestIdleCallback`
- Callbacks: error-first convention, callback hell, inversion of control
- ⭐ Promises: states, immutability, chaining, `then` returning values vs promises, thenables, error propagation
- The Promise executor runs synchronously; resolve/reject only once; resolving with another promise
- ⭐ `Promise.all` vs `allSettled` vs `race` vs `any` (empty input, rejection behavior); `Promise.resolve`, `Promise.reject`, `Promise.withResolvers`
- ⭐ `.then(a, b)` vs `.then(a).catch(b)`; `finally` semantics; unhandled rejections
- ⭐ `async`/`await`: return value, `try`/`catch`, `return await` vs `return`, top-level await, desugaring into promises
- ⭐ `await` in loops: `for` vs `forEach` vs `map` + `Promise.all` vs `for await`; sequential vs parallel vs limited concurrency
- Race conditions and stale responses (typeahead); cancellation with `AbortController` / `AbortSignal`; idempotency
- Retry, timeout, exponential backoff, rate limiting, request deduplication, caching
- ⭐ Debounce vs throttle: when to use which (search box, scroll, resize, button clicks)
- ⭐ Fetch API: why 404/500 does not reject; parsing the body; headers; credentials; streaming; `fetch` vs XHR vs axios; interceptors
- Web Workers, Shared Workers, Service Workers; `postMessage`, structured clone, transferables; `SharedArrayBuffer` and `Atomics`
- WebSocket vs SSE vs long polling vs polling; `BroadcastChannel`
- Observables vs Promises; EventEmitter; streams; pub/sub

### 1.10 Memory and performance

- ⭐ Garbage collection: reachability, mark-and-sweep, generational GC; why reference counting fails on cycles
- ⭐ Common memory leaks: accidental globals, forgotten timers, detached DOM nodes, listeners never removed, closures retaining large data, unbounded caches
- ⭐ How to find and fix a leak (DevTools heap snapshots, allocation timeline, performance monitor)
- ⭐ Reflow vs repaint; layout thrashing; batching DOM reads/writes; `DocumentFragment`; `requestAnimationFrame`; compositing, `will-change`, transforms
- ⭐ Debounce, throttle, memoization, lazy loading, code splitting, tree shaking, virtualization, pagination vs infinite scroll
- ⭐ Critical rendering path; `async` vs `defer` vs module scripts; `preload` / `prefetch` / `preconnect`
- ⭐ Core Web Vitals (LCP, INP, CLS) and how JavaScript affects each
- Big-O of common operations (array methods, object/Map/Set lookup, string concatenation, sorting); choosing data structures
- Main-thread blocking, long tasks, Web Workers, `scheduler.yield`
- HTTP caching, service-worker caching, CDN, compression, bundle-size analysis
- Measuring: `performance.now`, User Timing, Lighthouse, DevTools Performance tab

### 1.11 Browser, DOM and Web APIs

- DOM vs BOM; `Node` vs `Element`; `NodeList` vs `HTMLCollection` (live vs static)
- Selecting, creating and updating DOM: `querySelector(All)`, `closest`, `matches`, `insertAdjacentHTML`, `append`, `DocumentFragment`
- ⭐ `innerHTML` vs `textContent` vs `innerText` (security, performance, layout)
- ⭐ Event flow: capturing → target → bubbling; `addEventListener` options (`capture`, `once`, `passive`, `signal`)
- ⭐ `stopPropagation` vs `stopImmediatePropagation` vs `preventDefault`; `event.target` vs `event.currentTarget`
- ⭐ Event delegation: why, how, pitfalls; events that do not bubble (`focus`, `blur`, `mouseenter`); custom events (`CustomEvent`, `dispatchEvent`)
- ⭐ `DOMContentLoaded` vs `load` vs `beforeunload`; script `async` vs `defer`
- ⭐ Cookies vs `localStorage` vs `sessionStorage` vs IndexedDB vs Cache API: size, expiry, sync/async, security
- ⭐ Same-origin policy; CORS (simple vs preflight requests, headers, credentials); JSONP (legacy)
- ⭐ `IntersectionObserver` (lazy loading, infinite scroll), `MutationObserver`, `ResizeObserver`
- ⭐ History API (`pushState`, `popstate`) and how client-side routing works; hash vs history routing
- ⭐ Browser rendering pipeline: DOM + CSSOM → render tree → layout → paint → composite
- ⭐ What happens when you type a URL and press Enter?
- `URL` / `URLSearchParams`, `FormData`, Clipboard API, Page Visibility, `navigator.sendBeacon`
- Keyboard events (`key` vs `code`), pointer/touch events, passive scroll listeners, Drag and Drop API
- ⭐ Accessibility in JS: focus management, ARIA roles/attributes, keyboard navigation, roving tabindex, focus trapping in modals
- Shadow DOM, Custom Elements, Web Components (awareness)
- Feature detection vs UA sniffing; polyfill vs transpile; Babel; browserslist

### 1.12 Modules, tooling and testing

- ⭐ Module patterns: IIFE, CommonJS, AMD, UMD, ES modules
- ⭐ ESM vs CJS: static vs dynamic, live bindings vs value copies, sync vs async, circular dependencies, tree shaking, `import()`
- Named vs default exports; barrel files; re-exports; side-effect imports
- Dynamic imports and code splitting; `import.meta`; top-level await
- ⭐ What bundlers do (webpack, Vite, Rollup, esbuild): bundling, transpiling, minifying, tree shaking, HMR, source maps
- Babel, polyfills (core-js), browserslist; TypeScript vs JavaScript (why TS)
- npm: `dependencies` vs `devDependencies` vs `peerDependencies`; semver (`^`, `~`); lockfiles; npm vs yarn vs pnpm; `package.json` fields (`main`, `module`, `exports`)
- ESLint, Prettier, Husky, CI basics
- Testing: unit vs integration vs e2e; Jest/Vitest; mocking timers, `fetch` and modules; testing async code; writing testable code

### 1.13 Error handling and debugging

- ⭐ `try` / `catch` / `finally`: control flow, `return` inside `finally`, rethrowing
- Error types (`TypeError`, `ReferenceError`, `SyntaxError`, `RangeError`); custom errors via `extends Error`; `error.cause`
- ⭐ Error handling in callbacks, promises and async/await; `unhandledrejection`, `window.onerror`; global error logging
- Defensive coding, input validation, fail-fast vs fail-safe
- Debugging tools: breakpoints, conditional breakpoints, `debugger`, `console.table` / `group` / `time` / `trace`, network tab, source maps

### 1.14 Functional programming, patterns and architecture

- ⭐ FP principles: pure functions, immutability, composition, declarative vs imperative; immutability techniques (spread, freeze, Immer, structural sharing)
- ⭐ Design patterns in JS: Module, Singleton, Factory, Observer, Pub/Sub, Strategy, Decorator, Proxy, Command, Iterator, Facade, Builder, Middleware (chain of responsibility)
- ⭐ Observer vs Pub/Sub; Singleton via module cache; factory vs constructor
- Redux pattern: store, action, reducer, middleware, selectors; unidirectional data flow; why reducers must be pure
- Dependency injection; separation of concerns; SOLID/DRY/KISS applied to JS; code smells and refactoring
- Feature flags, telemetry/logging design, i18n basics (`Intl`)

### 1.15 Security

- ⭐ XSS (stored / reflected / DOM) and prevention: escaping, CSP, sanitization, `textContent`, DOMPurify
- ⭐ CSRF and prevention: tokens, `SameSite`, double-submit cookie
- ⭐ Where to store auth tokens: `localStorage` vs cookies (`HttpOnly`, `Secure`, `SameSite`); JWT pitfalls; refresh tokens
- ⭐ CORS misconfigurations; CORS vs CSRF
- Clickjacking (`X-Frame-Options`, `frame-ancestors`), SRI, HTTPS/HSTS
- Prototype pollution; dangers of `eval` / `new Function`; ReDoS; dependency and supply-chain risks (`npm audit`)

### 1.16 Modern JavaScript (ES6 → latest): know what, when and why

- ES6: `let`/`const`, arrow functions, classes, template literals, destructuring, default/rest/spread, modules, Promises, Symbol, iterators/generators, Map/Set/WeakMap/WeakSet, Proxy/Reflect
- ES2016–2018: `**`, `includes`, async/await, `Object.entries/values`, `padStart`, object rest/spread, `Promise.finally`, async iteration
- ES2019–2020: `flat`/`flatMap`, `Object.fromEntries`, optional catch binding, BigInt, `?.`, `??`, `Promise.allSettled`, dynamic `import()`, `globalThis`
- ES2021–2022: `replaceAll`, `Promise.any`, logical assignment, numeric separators, `WeakRef`, `at()`, `Object.hasOwn`, top-level await, class fields/private methods, static blocks, `error.cause`
- ES2023 → latest (verify the exact year/status on MDN or TC39): `findLast`, `toSorted`/`toReversed`/`toSpliced`/`with`, `Object.groupBy` / `Map.groupBy`, `Promise.withResolvers`, `Array.fromAsync`, new `Set` methods, iterator helpers, `Promise.try`
- Web API worth knowing: `structuredClone`. On the horizon: Temporal, decorators, explicit resource management (`using`)
- ⭐ Which ES6+ features do you use daily, and which problem did each one solve?

### 1.17 Node.js essentials (only if the role touches Node)

- ⭐ Node architecture: V8 + libuv, single-threaded event loop, thread pool, non-blocking I/O
- ⭐ Event loop phases; `process.nextTick` vs promise microtasks vs `setImmediate` vs `setTimeout`
- CommonJS `require` internals, module cache, `module.exports` vs `exports`, ESM interop
- Streams (readable/writable/duplex/transform), backpressure, Buffers, `pipeline`
- `EventEmitter`; `fs` sync vs async; `child_process`, `cluster`, `worker_threads`; scaling a Node app
- Express/Koa middleware flow; error-handling middleware; async error handling
- `uncaughtException` / `unhandledRejection`, graceful shutdown, env config, logging

## Part 2 — “Difference between X and Y” rapid-fire

*Write each answer in 3–4 lines plus a tiny code example.*

- ⭐ `var` / `let` / `const`
- ⭐ `==` / `===` / `Object.is`
- ⭐ `null` / `undefined` / undeclared
- ⭐ Function declaration / function expression / arrow function
- ⭐ `call` / `apply` / `bind`
- ⭐ `map` / `forEach` / `filter` / `reduce`
- ⭐ `for...in` / `for...of` / `forEach` / `for await...of`
- ⭐ `slice` / `splice` (and `toSpliced`)
- ⭐ Shallow copy / deep copy
- ⭐ `Object.freeze` / `Object.seal` / `const`
- ⭐ Callbacks / Promises / async-await
- ⭐ Microtask / macrotask
- ⭐ `Promise.all` / `allSettled` / `race` / `any`
- ⭐ Debounce / throttle
- ⭐ `setTimeout` / `setInterval` / `requestAnimationFrame`
- ⭐ Event bubbling / capturing
- ⭐ `stopPropagation` / `stopImmediatePropagation` / `preventDefault`
- ⭐ `event.target` / `event.currentTarget`
- ⭐ Cookies / `localStorage` / `sessionStorage` / IndexedDB
- ⭐ `__proto__` / `prototype`
- ⭐ Class / constructor function / factory function
- ⭐ `Object.create` / `new` / `Object.assign`
- ⭐ ES modules / CommonJS
- ⭐ Spread / rest
- ⭐ Pass by value / pass by reference / pass by sharing
- ⭐ Primitive / reference types
- ⭐ Synchronous / asynchronous; concurrency / parallelism
- ⭐ `innerHTML` / `textContent` / `innerText`
- ⭐ `async` / `defer`; `DOMContentLoaded` / `load`
- ⭐ Reflow / repaint
- `Map` / `Object`; `Set` / `Array`; `WeakMap` / `Map`; `WeakSet` / `Set`
- `parseInt` / `parseFloat` / `Number()` / unary `+`
- `isNaN` / `Number.isNaN`; `typeof` / `instanceof`; `Array.isArray` / `instanceof Array`
- `find` / `filter`; `some` / `every`; `includes` / `indexOf`; `flat` / `flatMap`
- `push` / `concat`; `for` loop / `forEach` (`break`, `continue`, `await`)
- Observer / Pub-Sub; composition / inheritance; mixin / inheritance
- Named / default exports; static / instance methods; getter / method
- Function scope / block scope; lexical / dynamic scope
- Currying / partial application; composition / pipe
- Pure / impure functions; mutable / immutable data
- `eval` / `new Function`; `JSON.stringify` / `toString`
- `WebSocket` / SSE / long polling; `fetch` / XHR / axios
- XSS / CSRF; CORS / CSRF; session cookies / JWT
- Web Worker / Service Worker / Shared Worker
- Interpreted / compiled / JIT
- `process.nextTick` / `setImmediate` / `setTimeout`
- `Object.keys` / `Object.getOwnPropertyNames` / `Reflect.ownKeys`
- `in` operator / `hasOwnProperty` / property is `undefined`
- `let` in a loop / `var` in a loop
- `return await` / `return` in async functions

## Part 3 — Definitions to master

*Write a crisp 1–2 line definition plus a tiny example for each term.*

- **Core language:** Closure · Hoisting · Temporal Dead Zone · Scope · Scope chain · Lexical environment · Execution context · Call stack · Heap · `this` · Strict mode · ASI · IIFE · Type coercion · Truthy/falsy · `NaN` · Short-circuiting · Destructuring · Spread/rest · Template literal · Tagged template · Optional chaining · Nullish coalescing · Symbol · BigInt · Wrapper object · Property descriptor · Getter/setter · Immutability · Shallow copy · Deep copy
- **Functions and patterns:** Higher-order function · Callback · Pure function · Side effect · Currying · Partial application · Composition · Memoization · Recursion · Tail call · Trampoline · Thunk · Generator · Iterator/iterable · Decorator · Mixin · Factory · Singleton · Observer · Pub/Sub · Middleware · Dependency injection · Module pattern
- **Objects and prototypes:** Prototype · Prototype chain · Constructor · Instance · Static member · Private field · Inheritance · Polymorphism · Encapsulation · Composition · Proxy · Reflect · WeakMap · WeakRef
- **Async:** Event loop · Task queue · Microtask queue · Macrotask · Callback hell · Promise · Thenable · async/await · Race condition · Debounce · Throttle · Polling · Long polling · WebSocket · Server-Sent Events · Web Worker · Service Worker · `AbortController` · Idempotency · Backpressure · Promisification · Concurrency · Parallelism · Non-blocking I/O
- **Browser and web:** DOM · BOM · CSSOM · Virtual DOM · Shadow DOM · Event bubbling · Event capturing · Event delegation · Reflow · Repaint · Critical rendering path · Lazy loading · Code splitting · Tree shaking · Bundler · Transpiler · Polyfill · Shim · Source map · HMR · SPA · SSR · CSR · SSG · Hydration · PWA · CORS · Same-origin policy · CSP · XSS · CSRF · JWT · Cookie flags (`HttpOnly`, `Secure`, `SameSite`) · LCP / INP / CLS
- **Memory and performance:** Garbage collection · Mark-and-sweep · Memory leak · Stack vs heap · Big-O · Layout thrashing · Virtualization/windowing · Hidden class (V8)

## Part 4 — Output-based questions

*Predict the output (and the order of logs) before running. Each numbered snippet is independent, so run them one at a time. Assume a non-strict browser script unless stated, then re-run in strict mode and in Node where it matters. Explain the rule behind every answer.*

### 4.1 Hoisting, scope and TDZ

```js
// 1
console.log(a);
var a = 10;

// 2
console.log(b);
let b = 10;

// 3
console.log(typeof c);
let c = 5;

// 4
foo();
function foo() { console.log('A'); }
var foo = function () { console.log('B'); };
foo();

// 5
var x = 1;
function test() {
  console.log(x);
  var x = 2;
}
test();

// 6
console.log(typeof fn);
var fn = 10;
function fn() {}

// 7
let v = 1;
{
  let v = 2;
  {
    var w = v;
  }
}
console.log(v, w);

// 8
(function () {
  var a = b = 5;
})();
console.log(typeof a, typeof b);

// 9
const person = { name: 'A' };
person.name = 'B';
person = { name: 'C' };
```

### 4.2 Closures and loops

```js
// 1
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);

// 2
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);

// 3
function makeCounter() {
  let count = 0;
  return { inc: () => ++count, get: () => count };
}
const c1 = makeCounter();
const c2 = makeCounter();
c1.inc(); c1.inc(); c2.inc();
console.log(c1.get(), c2.get());

// 4
const fns = [];
for (var j = 0; j < 3; j++) {
  fns.push(() => j);
}
console.log(fns.map((f) => f()));

// 5
const closures = [];
for (let k = 0; k < 3; k++) {
  closures.push(() => k++);
}
const [f0, , f2] = closures;
console.log(f0(), f0(), f2());

// 6
let n = 1;
const show = () => console.log(n);
n = 2;
show();

// 7
function once(fn) {
  let called = false, result;
  return (...args) => (called ? result : ((called = true), (result = fn(...args))));
}
const init = once(() => { console.log('init'); return 42; });
console.log(init(), init());
```

### 4.3 Type coercion and equality

```js
console.log(typeof null, typeof undefined, typeof NaN, typeof [], typeof function () {}, typeof class {});
console.log(1 + '2' + 3, 1 + +'2' + 3, '5' - 2, '5' + 2, '5' * '2');
console.log([] + [], [] + {}, [1, 2] + [3]);
console.log(true + true, true + '1', null + 1, undefined + 1);
console.log([] == ![], [] == false, null == undefined, null == 0, null >= 0, null > 0);
console.log(NaN === NaN, Object.is(NaN, NaN), Object.is(0, -0), 0 === -0);
console.log(0.1 + 0.2 === 0.3, 9007199254740992 === 9007199254740993);
console.log(Number(''), Number(' '), Number('12px'), parseInt('12px'), parseInt('0.9'), +[], +{}, +null, +undefined);
console.log(!!'0', !!'', !![], !!{}, !!NaN, !!-1);
console.log([10, 9, 1, 100].sort());
console.log(['1', '2', '3'].map(parseInt));
console.log(typeof typeof 1, typeof new String('a'), typeof String('a'));
console.log(new Boolean(false) ? 'yes' : 'no');
console.log('b' + 'a' + +'a' + 'a');
console.log([1, 2, 3] == '1,2,3', [] + null + 1, [[]] == 0);
console.log(Math.max(), Math.min(), Math.max([]), Math.max([1, 2]));
console.log(1 < 2 < 3, 3 > 2 > 1);
```

### 4.4 `this`

*Run in a non-strict script first, then in strict mode, then as a Node CommonJS file, and compare.*

```js
// 1
const obj = {
  name: 'obj',
  regular() { return this.name; },
  arrow: () => this.name,
  delayed() { setTimeout(function () { console.log(this.name); }, 0); },
  delayedArrow() { setTimeout(() => console.log(this.name), 0); },
};
console.log(obj.regular(), obj.arrow());
obj.delayed();
obj.delayedArrow();

// 2
const { regular } = obj;
console.log(regular());

// 3
function Person(name) { this.name = name; }
Person.prototype.hi = function () { return 'Hi ' + this.name; };
const p = new Person('A');
const hi = p.hi;
console.log(hi(), hi.call({ name: 'B' }), p.hi.bind({ name: 'C' }).call({ name: 'D' }));

// 4
const a = { v: 1, get() { return this.v; } };
const b = { v: 2 };
console.log(a.get(), (a.get)(), (b.get = a.get)(), (0, a.get)());

// 5
function f() { return this; }
console.log(f() === globalThis, f.call(5), f.call(null));

// 6
class T {
  x = 1;
  arrow = () => this.x;
  method() { return this?.x; }
}
const t = new T();
const { arrow, method } = t;
console.log(arrow(), method());
```

### 4.5 Event loop and async

```js
// helper used by 9 and 10
const wait = (ms, v) => new Promise((r) => setTimeout(() => r(v), ms));

// 1
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
queueMicrotask(() => console.log('4'));
(async () => { console.log('5'); await null; console.log('6'); })();
console.log('7');

// 2
setTimeout(() => console.log('t1'), 0);
setTimeout(() => console.log('t2'), 0);
Promise.resolve()
  .then(() => { console.log('p1'); setTimeout(() => console.log('t3'), 0); })
  .then(() => console.log('p2'));

// 3
async function a() { console.log('a1'); await b(); console.log('a2'); }
async function b() { console.log('b'); }
console.log('start');
a();
new Promise((res) => { console.log('p'); res(); }).then(() => console.log('then'));
console.log('end');

// 4
Promise.resolve(1)
  .then((x) => x + 1)
  .then(() => { throw new Error('boom'); })
  .catch(() => 10)
  .then((x) => console.log(x))
  .finally(() => console.log('done'));

// 5
const p = new Promise((resolve, reject) => {
  console.log('A');
  resolve('B');
  reject('C');
  console.log('D');
});
p.then(console.log).catch(console.log);

// 6
async function f() { return 1; }
console.log(f());
f().then(console.log);
console.log('after');

// 7
setTimeout(() => console.log('timeout'), 0);
(async () => {
  console.log('in');
  await new Promise((r) => setTimeout(r, 0));
  console.log('resumed');
})();
console.log('out');

// 8
Promise.reject('err')
  .catch((e) => { console.log('c1', e); return 'ok'; })
  .then((v) => { console.log('t1', v); throw 'err2'; })
  .catch((e) => console.log('c2', e))
  .then(() => console.log('end'));

// 9
(async () => {
  const r1 = await Promise.all([wait(300, 'a'), wait(100, 'b')]);
  const r2 = await Promise.race([wait(300, 'c'), wait(100, 'd')]);
  const r3 = await Promise.allSettled([Promise.reject('e'), wait(50, 'f')]);
  console.log(r1, r2, r3);
})();

// 10
[1, 2, 3].forEach(async (n) => {
  await wait(100 * (4 - n));
  console.log(n);
});
console.log('sync done');

// 11
setTimeout(() => console.log('timer'), 0);
const end = Date.now() + 1000;
while (Date.now() < end) {}
console.log('loop done');
```

### 4.6 Prototypes and classes

```js
// 1
function A() {}
A.prototype.x = 1;
const a = new A();
A.prototype = { x: 2 };
const b = new A();
console.log(a.x, b.x, a.constructor === A, b.constructor === A);

// 2
const base = { greet() { return 'base'; } };
const child = Object.create(base);
child.greet = function () { return 'child+' + base.greet.call(this); };
delete child.greet;
console.log(child.greet(), Object.keys(child), 'greet' in child, child.hasOwnProperty('greet'));

// 3
class P {
  constructor() { this.n = 'p'; this.init(); }
  init() { console.log('P', this.n); }
}
class C extends P {
  constructor() { super(); this.n = 'c'; }
  init() { console.log('C', this.n); }
}
new C();

// 4
class Animal { static kind() { return 'animal'; } speak() { return '...'; } }
class Dog extends Animal { speak() { return super.speak() + ' woof'; } }
console.log(Dog.kind(), new Dog().speak(), Object.getPrototypeOf(Dog) === Animal);

// 5
function Foo() {}
console.log(Foo.prototype.constructor === Foo, Foo.__proto__ === Function.prototype, Object.getPrototypeOf(Foo.prototype) === Object.prototype);

// 6
const o = { a: 1 };
const c = Object.create(o);
c.b = 2;
for (const k in c) console.log(k);
console.log(Object.keys(c), JSON.stringify(c));

// 7
console.log(typeof Object, typeof Function, Object instanceof Function, Function instanceof Object);

// 8
class Counter {
  #count = 0;
  inc() { return ++this.#count; }
}
const k = new Counter();
k.inc();
console.log(k.count, k.inc());
```

### 4.7 Objects, references and copying

```js
// 1
const a = { n: 1 };
const b = a;
b.n = 2;
console.log(a.n, a === b, { n: 2 } === { n: 2 });

// 2
let x = { k: 1 };
function mutate(o) { o.k = 2; o = { k: 3 }; return o; }
const y = mutate(x);
console.log(x.k, y.k);

// 3
const orig = { a: { b: 1 }, c: [1, 2] };
const s1 = { ...orig };
const s2 = JSON.parse(JSON.stringify(orig));
s1.a.b = 99;
s2.c.push(3);
console.log(orig);

// 4
const key1 = {}, key2 = {};
const m = {};
m[key1] = 'one';
m[key2] = 'two';
console.log(Object.keys(m), m[key1]);

// 5 (sloppy mode, then strict mode)
const frozen = Object.freeze({ a: 1, nested: { b: 1 } });
frozen.a = 2;
frozen.nested.b = 2;
frozen.c = 3;
console.log(frozen, Object.isFrozen(frozen));

// 6
console.log(JSON.stringify({ a: undefined, b: () => {}, c: NaN, d: new Date(0), e: [undefined], f: Symbol('s') }));

// 7
const obj = { 2: 'b', 1: 'a', z: 'z', y: 'y', [Symbol('s')]: 's' };
console.log(Object.keys(obj), JSON.stringify(obj));

// 8
const o1 = { a: 1, b: { c: 2 } };
const { a: A1, b: { c }, d = 4, ...rest } = { ...o1, e: 5 };
console.log(A1, c, d, rest);

// 9
const arr = [1, 2, 3];
const [first, , third = 10, fourth = 20] = arr;
console.log(first, third, fourth);

// 10
const s = new Set([1, 2, 2, '2', NaN, NaN, {}, {}]);
const mp = new Map([[{}, 1]]);
console.log(s.size, mp.get({}), [...new Set('hello')].join(''));
```

### 4.8 Arrays, functions and miscellaneous

```js
// 1
const arr = [1, 2, 3];
arr[10] = 5;
console.log(arr.length, arr[5], arr.filter(() => true).length);

// 2
console.log([1, 2, 3].map((n) => { n * 2; }), [1, 2, 3].map((n) => ({ n })));

// 3
console.log([NaN].indexOf(NaN), [NaN].includes(NaN), [1, 2, 3].at(-1));

// 4
const a = [1, 2, 3];
a.length = 1;
a[3] = 4;
console.log(a, a.length);

// 5
console.log([...'hello'].map((ch, i, all) => all.length - i));

// 6
function f(a, b = a + 1, c = b * 2) { return [a, b, c]; }
console.log(f(1), f(1, undefined, 5), f(1, null), f.length);

// 7
function g() { return arguments.length; }
console.log(g(), g(undefined), g(1, 2, 3), ((a, b) => {}).length);

// 8
const named = function inner() { return typeof inner; };
console.log(typeof inner, named());

// 9
function ret() {
  return
  { ok: true };
}
console.log(ret());

// 10
function t1() { try { return 'try'; } finally { console.log('finally'); } }
function t2() { try { throw 1; } catch (e) { return 'catch'; } finally { return 'finally'; } }
console.log(t1(), t2());

// 11
console.log(0 || 'a' && 'b', null ?? 'x', 0 ?? 'x', 0 || 'x', '' && 'y');

// 12
switch (3) {
  case 1: console.log(1);
  default: console.log('d');
  case 2: console.log(2); break;
  case 4: console.log(4);
}

// 13
console.log(typeof undeclaredVar);
try { undeclaredVar; } catch (e) { console.log(e.name); }

// 14
const sym1 = Symbol('a'), sym2 = Symbol('a');
console.log(sym1 === sym2, Symbol.for('a') === Symbol.for('a'), sym1.toString());

// 15
function* gen() {
  const x = yield 1;
  console.log('x =', x);
  const y = yield x + 1;
  return y;
}
const it = gen();
console.log(it.next(), it.next(5), it.next(7), it.next());

// 16
const px = new Proxy({}, { get: (t, k) => (k in t ? t[k] : `no ${String(k)}`) });
px.a = 1;
console.log(px.a, px.b);
```

### 4.9 DOM events: predict the log order

```html
<div id='outer'>
  <div id='inner'>
    <button id='btn'>Click</button>
  </div>
</div>
<script>
  outer.addEventListener('click', () => console.log('outer bubble'));
  outer.addEventListener('click', () => console.log('outer capture'), true);
  inner.addEventListener('click', () => console.log('inner'));
  btn.addEventListener('click', () => console.log('btn'));
  btn.addEventListener('click', () => console.log('btn capture'), true);
</script>
```

- What prints when the button is clicked?
- What changes if `inner` calls `stopPropagation()`? What if the first `btn` listener calls `stopImmediatePropagation()`?
- What changes if the listeners are registered in the reverse order?
- What changes if the click is triggered with `btn.click()` instead of a real click?

### 4.10 Node.js ordering

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

## Part 5 — Code-writing questions (hands-on)

*Tags: ⭐ = very likely, \[E\] easy, \[M\] medium, \[H\] hard. Write the implementation, then test edge cases (empty input, `this`, sparse arrays, errors, async timing).*

### 5.1 Polyfills: re-implement built-ins

- ⭐ \[E\] `Array.prototype.map`, `filter`, `forEach`, `reduce` (with and without an initial value, `thisArg`, sparse arrays)
- &#91;E\] `find`, `findIndex`, `some`, `every`, `includes`, `indexOf`, `fill`, `at`
- ⭐ \[M\] `Array.prototype.flat(depth)` (recursive, iterative, with `reduce`) and `flatMap`
- &#91;M\] `Array.from`, `Array.of`, `Array.prototype.sort` (merge sort with a comparator), `concat`; \[H\] `splice`
- ⭐ \[M\] `Function.prototype.call`, `apply`, `bind` (partial arguments, `new` support)
- ⭐ \[M\] The `new` operator, `instanceof`, `Object.create`, `Object.assign`, `Object.entries` / `Object.fromEntries`
- &#91;M\] `JSON.stringify` and `JSON.parse` (basic cases), `Object.is`, a reliable `getType()`
- ⭐ \[H\] `Promise` from scratch (executor, `then` chaining, `catch`, `finally`, async resolution, thenable adoption)
- ⭐ \[M\] `Promise.all`, `allSettled`, `race`, `any`, `Promise.resolve` / `reject`
- &#91;M\] `setInterval` using `setTimeout` (and the reverse), `clearAllTimeouts`, a cancelable `sleep`
- &#91;E\] String helpers (`trim`, `repeat`, `padStart`, `replaceAll`), `Number.isInteger`, `Math.max` for arrays
- &#91;M\] A `range()` iterable using `Symbol.iterator`, then again using a generator

### 5.2 Function and async utilities (highest frequency)

- ⭐ \[M\] `debounce` (trailing; leading option; `cancel`, `flush`; preserves `this` and arguments)
- ⭐ \[M\] `throttle` (leading/trailing; timestamp vs timer version)
- ⭐ \[E\] `once`, `after(n)`, `before(n)`, `negate`
- ⭐ \[M\] `memoize` (single → multiple arguments, custom key resolver, TTL, max cache size)
- ⭐ \[M\] `curry` (fixed arity, placeholders, infinite currying such as `sum(1)(2)(3)()`)
- ⭐ \[E\] `compose` / `pipe` (sync) and `asyncPipe`
- &#91;M\] `partial`, `partialRight`, `flip`, `unary`, `spread`
- ⭐ \[M\] `retry(fn, attempts, delay)` with exponential backoff; `timeout(promise, ms)`; `sleep(ms)`; `promisify`
- ⭐ \[M\] Concurrency control: `promisePool(tasks, limit)`, `mapLimit`, task queue/scheduler, run in series / parallel / batches
- &#91;M\] `fetchWithTimeout`, `fetchWithRetry`, request deduplication/caching, cancelable requests via `AbortController`
- &#91;M\] Polling helper (until a condition is met, with max attempts and a timeout)
- ⭐ \[M\] `EventEmitter` (`on`, `off`, `once`, `emit`); Pub/Sub with topics; Observer pattern
- &#91;M\] Express/Koa-style middleware pipeline (`use` / `next`); plugin system; dependency-injection container
- &#91;M\] `useState` / `useEffect`-style hooks built with closures
- &#91;M\] Redux-style `createStore` (`getState`, `dispatch`, `subscribe`), `combineReducers`, `applyMiddleware`
- &#91;H\] Proxy-based reactivity (`reactive`, `effect`, `computed`)

### 5.3 Object and array utilities (lodash-style)

- ⭐ \[M\] `deepClone` (circular references, `Date`, `RegExp`, `Map`, `Set`, symbols, prototypes)
- ⭐ \[M\] `deepEqual` / `isEqual`
- ⭐ \[E–M\] Flatten an array (recursive, iterative, depth-limited); `flattenObject` (`{ a: { b: 1 } }` → `{ 'a.b': 1 }`); `unflatten`
- ⭐ \[M\] `get(obj, 'a.b[0].c', default)`, `set`, `has`, `pick`, `omit`
- &#91;M\] `deepMerge`, `deepFreeze`, object `diff`, deep search / find the path to a value in nested data
- ⭐ \[E\] `groupBy`, `countBy`, `chunk`, `zip` / `unzip`, `uniq` / `uniqBy`, `partition`, `range`, `compact`, `difference` / `intersection` / `union`
- &#91;E\] `shuffle` (Fisher–Yates), `sample`, multi-key `sortBy`, `keyBy`, `invert`, `mapKeys` / `mapValues`
- &#91;M\] Flat list ⇄ tree (parent/child ids); flatten nested comments; build a breadcrumb from a tree
- &#91;M\] Immutable nested updates (`produce`-like; `update` at a path without mutation)
- &#91;M\] Query string ⇄ object, URL parser, template engine (`'Hello {{user.name}}'`), `classnames`, case converters (`camelCase`, `snake_case`, `kebab-case`), `truncate`, `escapeHTML`
- &#91;M\] Deep traversal: sum all numbers in a nested object, count keys, max depth, stringify cyclic structures

### 5.4 Data structures and caches

- ⭐ \[M\] LRU cache: Map-based first, then doubly linked list + hash map with O(1) `get` / `put`
- &#91;H\] LFU cache; TTL cache; max-size cache with eviction policies
- &#91;M\] Stack, queue, deque, linked list (reverse, cycle detection, merge), binary tree (BFS/DFS, recursive and iterative), BST (insert/search/delete), trie (autocomplete), graph (BFS/DFS), heap / priority queue
- &#91;M\] Hash map with collision handling; `Set` / `Map` from scratch; an iterable class using `Symbol.iterator`; a linked list with an iterator or generator

### 5.5 Problem solving in JavaScript

- **Strings:** reverse a string / words; palindrome; anagram; group anagrams; first non-repeating character; character frequency; longest substring without repeating characters; longest common prefix; string compression (`aabcc` → `a2b1c2`); count vowels; capitalize words; valid parentheses; implement `atoi`; Roman ↔ integer
- **Arrays:** two-sum; remove duplicates (several ways); find the missing/duplicate number; move zeros; rotate an array; max subarray (Kadane); merge sorted arrays; merge intervals; intersection of arrays; second largest; subarray sum equals k; product except self; binary search; spiral matrix; rotate/transpose a matrix
- **Numbers:** FizzBuzz; prime check and sieve; Fibonacci (recursive, memoized, iterative, generator); factorial; GCD/LCM; reverse an integer; `power(x, n)`; sum of digits; Armstrong number; binary ↔ decimal; add two big numbers given as strings
- **Recursion:** permutations / combinations / subsets; Tower of Hanoi; generate parentheses; deep sum; flatten nested structures
- **Tricky classics:** `sum(1)(2)(3)`; chainable `calc.add(2).multiply(3).value()`; `[1, 2, 3].sum()` via the prototype; make `a == 1 && a == 2 && a == 3` true; a private counter; swap without a temp variable; sort strings by length, then alphabetically

### 5.6 Async and event-loop coding exercises

- ⭐ Print 1 to 5, one per second (fix the `var` loop, then `let`, recursion, promises, async/await)
- ⭐ Run N async tasks in series, in parallel and in batches of k, returning results in order
- Task scheduler with priority and concurrency; job queue with retries
- Fetch from several APIs, handle partial failure, cancel stale requests (latest wins)
- Client-side rate limiter (token bucket / sliding window)
- Debounced, cancelable async search that ignores out-of-order responses
- Run an `async` function using generators (a mini `co`)
- Write your own event-loop ordering puzzles (`setTimeout`, promises, `async`/`await`, `queueMicrotask`, `MutationObserver`)

## Part 6 — Machine coding (UI) problems

*Build each in 60–90 minutes: core features first, then edge cases and extras. Do the ⭐ ones in vanilla JS and again in your framework.*

### 6.1 Problem list (⭐ = most frequently asked)

1. ⭐ **Todo app:** add/edit/delete/toggle, filters (all/active/done), persistence (`localStorage`), bulk actions, empty state
2. ⭐ **Autocomplete / typeahead:** debounce, mock API, keyboard navigation (↑ ↓ Enter Esc), highlighted matches, caching, stale-response handling, loading/error/empty states, `aria-activedescendant`
3. ⭐ **Accordion / FAQ:** single vs multi-open, keyboard + ARIA, animation, controlled/uncontrolled, nested
4. ⭐ **Tabs:** keyboard navigation, lazy content, dynamic tabs, URL hash sync
5. ⭐ **Star rating:** hover preview, half stars, read-only, controlled, keyboard support
6. ⭐ **Modal / dialog:** ESC and outside click, focus trap, scroll lock, return focus, stacked modals, portal
7. ⭐ **Image carousel / slider:** prev/next, dots, autoplay, infinite loop, swipe/drag, lazy images, pause on hover
8. ⭐ **Infinite scroll / lazy-loaded list:** `IntersectionObserver`, pagination, loading states, de-duplication, scroll restoration, virtualization (bonus)
9. ⭐ **Nested comments (Reddit-style):** add/reply/edit/delete, collapse/expand, recursive rendering, immutable updates, sorting
10. ⭐ **File explorer / tree view:** expand/collapse, add/rename/delete, nested data, keyboard support, search/filter
11. ⭐ **Progress bars:** a single animated bar; multiple bars queued or in parallel; pause/resume; accessibility
12. ⭐ **Tic-tac-toe (n×n):** O(1) win detection, draw, undo/redo, history/time travel, reset, AI (bonus)
13. ⭐ **Toast / notification system:** queue, auto-dismiss, stacking positions, pause on hover, API (`show`, `dismiss`), types
14. ⭐ **Data table:** sort, filter/search, pagination, column resize/hide, row selection, sticky header, large datasets
15. ⭐ **OTP / PIN input:** auto-focus next, backspace navigation, paste handling, validation, resend timer
16. ⭐ **Stopwatch / countdown / Pomodoro:** start/pause/reset/lap, drift-free timing with `Date.now`, cleanup
17. ⭐ **Forms with validation:** signup/login, multi-step wizard, sync + async validation (debounced username check), error messages, password-strength meter, accessibility
18. ⭐ **Search with debounce + API (GitHub / movies / weather):** loading/error states, cancel stale requests, caching, pagination
19. ⭐ **Counter with undo/redo;** like/reaction button with optimistic UI and rollback
20. ⭐ **Dropdowns:** custom select, multi-select, tags/chips input, cascading dropdowns (country → state → city), searchable select
21. ⭐ **Shopping cart / product listing:** filters, sort, quantity, totals/discounts, persistence, debounced search
22. ⭐ **Dark-mode toggle:** CSS variables, persistence, `prefers-color-scheme`
23. **Tooltip / popover / dropdown menu** with viewport-aware positioning
24. **Pagination component:** ellipsis, page size, URL sync
25. **Clocks and calendars:** digital/analog clock, world clock, calendar / date picker, countdown to a date
26. **Quiz / MCQ app:** timer, scoring, review, results
27. **Kanban board:** drag and drop between columns, reorder, persistence
28. **Sortable / drag-reorder list** (HTML5 DnD and pointer events)
29. **Chat UI:** message list, auto-scroll, typing indicator, optimistic send, retry, load older messages
30. **Image gallery / lightbox / masonry:** category filter, keyboard navigation, lazy load
31. **Games:** memory card flip, Snake, 2048, Minesweeper, Connect-4, Wordle, whack-a-mole, Sudoku validator, Game of Life, Tetris \[H\]
32. **Calculator:** expression parsing, keyboard input, history, precision
33. **Traffic light / state-machine UI** with configurable timings
34. **Small widgets:** transfer list, stepper, breadcrumbs, skeleton loader, back-to-top, copy-to-clipboard, character counter, toggle switch, show/hide password, poll/voting
35. **Expense tracker:** CRUD, categories, filters, SVG/canvas chart, `localStorage`
36. **Job board / Hacker News feed:** load-more pagination, per-item fetches, concurrency
37. **Converters and calculators:** currency/unit converter, tip or EMI calculator
38. **Layout widgets:** context menu, resizable split panes, scrollspy / table of contents, sidebar navigation
39. &#91;H\] **Virtualized list** (fixed → variable height), infinite carousel, marquee
40. &#91;H\] **Spreadsheet-lite** (formulas like `=A1+B1`, dependency updates), mini rich-text editor, Markdown previewer
41. &#91;H\] **Booking-style problems:** seat booking, meeting-room scheduler with conflict detection, elevator simulation, parking lot

### 6.2 What interviewers evaluate

- Clarifying requirements and stating assumptions before coding; time-boxing (core first, extras later)
- Component/module breakdown; separation of data, logic and view; naming; folder structure
- State design: what is state vs derived; single source of truth; immutable updates
- Edge cases: empty/loading/error states, rapid clicks, duplicate requests, invalid input, large lists
- Performance: debounce/throttle, event delegation, memoization, avoiding unnecessary re-renders and reflows, virtualization
- Accessibility: semantic HTML, keyboard support, ARIA, focus management
- Clean code: small reusable functions, no globals, config-driven, error handling, cleanup of listeners and timers
- Extensibility and testability: “how would you add feature X?”; basic responsive styling
- Talking through trade-offs while you code

## Part 7 — Senior-level discussion and frontend system design

### 7.1 Debugging and performance scenarios

- Walk through debugging: a memory leak in production; a page that janks while scrolling; a slow initial load; a flaky async bug; a production-only error with a minified stack trace
- How do you improve a slow page? (measure → find the bottleneck → fix → verify)
- How do you handle API errors, retries, caching, pagination and auth-token refresh on the client?
- How do you manage state at scale? When would you not use a global store?

### 7.2 Architecture and trade-offs

- How do you structure a large JS codebase (folders, module boundaries, monorepo, shared libraries, lint rules, code-review standards)?
- SPA vs MPA vs SSR/SSG; CSR vs SSR hydration; REST vs GraphQL; WebSocket vs SSE vs polling; monolith vs micro-frontends
- Migration stories (JS → TypeScript, class components → hooks, webpack → Vite): how did you plan and de-risk them?

### 7.3 Frontend system design prompts

- Autocomplete / typeahead; news feed / infinite scroll; image carousel; chat app; notification system; collaborative editor; e-commerce listing; video player; real-time dashboard; offline-first PWA; design system / component library; feature flags + A/B testing client; analytics/logging SDK; i18n; file upload with progress and resume; drag-and-drop builder; rate-limited API client; permissions/RBAC on the frontend
- Framework to answer each one: requirements → API contract → data model → component architecture → state → performance → caching → accessibility → error handling → security → testing → monitoring

### 7.4 Behavioral questions for 3–5 years

- Your biggest technical challenge; a bug that took you days; a disagreement with a teammate or PM; mentoring juniors; a production incident you handled; trade-offs made under a deadline; how you keep up with the ecosystem

### 7.5 Adjacent topics often paired with JavaScript (check the job description)

- HTML/CSS (box model, flexbox/grid, specificity, positioning), a framework (React/Vue/Angular fundamentals), TypeScript basics, HTTP/REST and browser networking, accessibility, testing, Git, data structures and algorithms
