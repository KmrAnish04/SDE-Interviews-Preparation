I'll quickly check the current Node.js behaviour and run the examples, because the `require()` and ES module rules changed in recent versions.

## CommonJS vs ES Modules

🧠 **Remember:** *CommonJS loads **while the code runs**. ES modules are linked **before the code runs**.*

### Interview answer
> "Both are module systems for splitting code into reusable files. **CommonJS** is Node's original system, using `require` and `module.exports`, and it loads modules **synchronously** at runtime. **ES modules (ESM)** are the official JavaScript standard, using `import` and `export`. Their **static structure** lets imports be analysed before execution."

### Syntax
**CommonJS**
```js
// math.js
const add = (a, b) => a + b;
module.exports = { add };

// app.js
const { add } = require('./math');
```

**ES module**
```js
// math.mjs
export const add = (a, b) => a + b;   // named export
export default function sub(a, b) { return a - b; } // default export

// app.mjs
import sub, { add } from './math.mjs';
```

### Key differences
| Point                           | CommonJS                    | ES modules                       |
| ------------------------------- | --------------------------- | -------------------------------- |
| Syntax                          | `require`, `module.exports` | `import`, `export`               |
| Loading                         | Synchronous                 | Asynchronous process             |
| Imports resolved                | At runtime                  | Static imports: before execution |
| `require`/`import` inside `if`  | Allowed                     | Only dynamic `import()`          |
| Exported values                 | An ordinary object          | **Live bindings**                |
| Top-level `await`               | No                          | Yes                              |
| Strict mode                     | Optional                    | Always                           |
| File extension in relative path | Optional                    | Required                         |
| Tree shaking by bundlers        | Harder                      | Easier                           |

### Most asked: value vs live binding
**CommonJS**
```js
// counter.js
let count = 0;
const increment = () => { count++; };
module.exports = { count, increment };

// app.js
const counter = require('./counter');
counter.increment();
console.log(counter.count); // 0, the object stored the old value
```

**ESM**
```js
// counter.mjs
export let count = 0;
export const increment = () => { count++; };

// app.mjs
import { count, increment } from './counter.mjs';
increment();
console.log(count); // 1, reads the current value
```
Imported bindings are **read-only**: `count++` in `app.mjs` throws a `TypeError`.

### How they work internally
- **CommonJS:** resolve → load → **wrap in a function** → execute → cache. The wrapper provides `exports`, `require`, `module`, `__filename` and `__dirname`.
- **ESM:** **construction** (find and parse files) → **instantiation** (link imports to exports) → **evaluation** (run code).

### How Node decides which one
- `.cjs` → CommonJS
- `.mjs` → ESM
- `.js` → depends on `"type"` in the nearest `package.json` (`"module"` or `"commonjs"`). Without it, CommonJS is the default, but newer versions can detect ESM syntax.

### Using them together
```js
// ESM importing CommonJS
import lib from './lib.cjs';

// CommonJS importing ESM: works in all modern versions
async function load() {
  const math = await import('./math.mjs');
  math.add(2, 3);
}

// CommonJS requiring ESM: newer versions only
const math = require('./math.mjs');
math.default(5, 2); // default export is under .default
```
`require()` of ESM works without a flag from **Node 20.19 and 22.12**, and was marked [stable in 25.4](https://socket.dev/blog/node-js-25-4-0-ships-with-stable-require-esm). It **fails if the module or its dependencies use top-level `await`** (`ERR_REQUIRE_ASYNC_MODULE`).

### 🎯 Senior-level traps
- **`exports = { add }` doesn't work.** It only reassigns the local variable. Use `module.exports = { add }`.
- **No `__dirname` in ESM.** Use `import.meta.dirname` (Node 20.11+).
- **Are modules loaded twice?** Normally no. Both systems **cache** them.
- **Circular dependencies:** CommonJS can give you **partial exports**. ESM can throw a `ReferenceError` if you access a `let`, `const` or `class` binding before it's initialised.
- **TypeScript `import` doesn't guarantee ESM.** It may compile to `require`, depending on your config.

### Closing line
> "For new projects I'd prefer ESM because it's the standard. For an existing CommonJS codebase, I'd migrate only if there's a clear benefit."
>

<br>
<br>
<br>

## All import and export forms

🧠 **Remember:** *CommonJS exports **one box** (`module.exports`). ESM exports **many named items** plus **one default**.*

## CommonJS

### Export
```js
// Style 1: add properties to the box
exports.add = add;
module.exports.sub = sub;
Object.assign(module.exports, { mul, div });

// Style 2: replace the whole box (don't mix with style 1)
module.exports = { add, sub };
module.exports = function logger() {};   // a function
module.exports = class UserService {};   // a class

// Re-export
module.exports = require('./math');
module.exports = { ...require('./math'), ...require('./string') };
```

### Import
```js
const math = require('./math');             // whole export
const { add } = require('./math');          // destructure
const { add: sum } = require('./math');     // rename
const sub = require('./math').sub;          // one property
require('./setup');                         // side effect only
const log = require('./logger')('app');     // require and call
const fs = require('node:fs');              // built-in
const express = require('express');         // npm package
const config = require('./config.json');    // JSON
const utils = require('./utils');           // folder → utils/index.js
const lang = require(`./lang/${code}`);     // dynamic path
```

## ES Modules

### Export
```js
// Named: inline
export const a = 1;
export let b = 2;
export var c = 3;
export function f() {}
export async function g() {}
export function* h() {}
export class K {}
export const { x, y } = point;
export const [m, n] = list;

// Named: as a list, with optional rename
export { d, e as renamed };

// Default: pick ONLY ONE per file
export default function main() {}
export default class User {}
export default { port: 3000 };
export { main as default };

// Re-export (used in "barrel" index files)
export { add, sub as minus } from './math.js';
export * from './math.js';                  // all named, NOT default
export * as math from './math.js';          // grouped under one name
export { default } from './user.js';
export { default as User } from './user.js';
export { helper as default } from './utils.js';
```

### Import
```js
import User from './user.js';                  // default
import { add, sub } from './math.js';          // named
import { add as sum } from './math.js';        // rename
import User, { ROLES } from './user.js';       // default + named
import * as math from './math.js';             // namespace
import User, * as all from './user.js';        // default + namespace
import { default as Account } from './user.js';
import './setup.js';                           // side effect only
import { readFile } from 'node:fs/promises';   // built-in
import express from 'express';                 // npm package
import config from './config.json' with { type: 'json' };

// Dynamic: works in both ESM and CommonJS
const math = await import('./math.js');
const { default: User, ROLES } = await import('./user.js');
```
In CommonJS, use that `await` inside an `async` function.

## Mixing the two
```js
// Inside ESM, loading CommonJS
import lib from './lib.cjs';              // default = module.exports
import * as ns from './lib.cjs';          // namespace
import { add } from './lib.cjs';          // only if Node can detect the name

import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
const legacy = require('./lib.cjs');

// Inside CommonJS, loading ESM
const m1 = await import('./math.mjs');    // inside an async function
const m2 = require('./math.mjs');         // Node 20.19+ / 22.12+, no top-level await
```

## 🎯 Senior-level traps
- **`module.exports = {...}` after `exports.x = ...`** throws away `x`.
- **`export default count`** exports the value at that moment. **`export { count as default }`** is a live binding.
- **`export *`** never includes the default export.
- **`export default const x = 1`** is a `SyntaxError`.
- **Named imports from CommonJS** depend on static detection. In my test, names added with `Object.assign` couldn't be imported by name.
- **Static `import`** is hoisted, top-level only and takes a fixed string. Use `import()` for conditions or dynamic paths.

### Interview line
> "CommonJS has `require` and `module.exports`. ESM has named exports, a default export and re-exports, imported statically with `import` or lazily with `import()`."

These cover interview and daily use. I've left out niche forms such as WebAssembly and native addon imports.