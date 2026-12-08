## Q25: How does `require()` find a module, and how does caching work?

**One-line answer:** `require()` turns the name into an **absolute file path**, loads and runs that file **once**, and stores its `module.exports` in `require.cache` under that path. Every later `require` of the same path returns the stored object.

---

### Part 1: How it finds the module

**Step 1. What kind of name is it?**

| You write                 | Node treats it as       | Looks in                                                       |
| ------------------------- | ----------------------- | -------------------------------------------------------------- |
| `'fs'` or `'node:fs'`     | **core module**         | built in, checked first and never searched on disk             |
| `'./a'`, `'../a'`, `'/a'` | **file or folder path** | relative to the **current file**, not to the working directory |
| `'express'`               | **package**             | `node_modules` folders                                         |

**Step 2. For a path, try these in order:**
1. The exact file: `./a`
2. With extensions: `./a.js`, then `./a.json`, then `./a.node`
3. As a folder: use `main` from its `package.json`, otherwise `index.js`

I checked this on Node 22: `require('./lib')` resolved to `lib/index.js`.

**Step 3. For a package name, walk up the folders:**
```
/app/src/node_modules/express
/app/node_modules/express      ← usually found here
/node_modules/express
```
It then tries the global folders. If nothing matches, you get `MODULE_NOT_FOUND`.

**Debug tip:** `require.resolve('x')` shows the exact file it would load, without loading it.

---

### Part 2: How caching works

```javascript
const a = require('./counter'); // file runs, result saved
const b = require('./counter'); // NOT run again, same object returned
a === b; // true
```

- **The cache key is the full resolved path**, not the text you typed. `./counter` and `./counter.js` are the same entry. `require.cache` is a plain object you can inspect.
- **The module body runs only once.** I confirmed this: `counter.js RUNNING` printed one time, even though it was required twice.
- **Consequence 1: shared state.** Every file that requires it gets the **same object**. That's why a database connection or config module works as a singleton.
- **Consequence 2: edits need a restart.** A running process keeps the old version, which is why dev tools restart Node on file changes.
- **Different paths mean different copies.** The same package installed in two `node_modules` folders is two modules with two states.

**Forcing a reload (rare, mostly tests):**
```javascript
delete require.cache[require.resolve('./counter')];
const fresh = require('./counter'); // runs again, state restarts
```
I ran this: the count restarted at 1 and the result was a new object.

---

### Senior-level follow-ups

**1. Circular dependencies.** The module is put in the cache **before** its code finishes running. If A requires B and B requires A, B receives A's **half-finished** `module.exports`. That's why you sometimes see `undefined` instead of an error. Fix it by restructuring, or by requiring lazily inside a function.

**2. `module.exports` versus `exports`.** `require` returns `module.exports`. `exports` is only a shortcut pointing at it, so `exports = {...}` changes nothing; `module.exports = {...}` does.

**3. ESM is different.** `import` is cached by **URL**, and loads **asynchronously**. There is no `require.cache` in ESM, so you can't delete entries to reload a module.

**4. Core modules:** `require('fs')` always wins over a package named `fs` in `node_modules`.

---

### Interview answer in 20 seconds
> "`require` resolves the name to an absolute path: core modules first, then relative paths with file extensions and `index.js`, then `node_modules` folders walking up the tree. It runs the file once, caches `module.exports` in `require.cache` by resolved path, and returns the same object afterwards. That makes modules singletons. Circular requires return a partially filled exports object."