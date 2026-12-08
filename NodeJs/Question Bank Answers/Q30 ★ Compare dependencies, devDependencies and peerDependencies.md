## Q30: `dependencies` vs `devDependencies` vs `peerDependencies`

**One-line rule for each:**
- **dependencies**: "I need this to run."
- **devDependencies**: "I need this only while building or testing."
- **peerDependencies**: "I need this, but **you** (the app that installs me) must provide it. I won't install my own copy."

|                                                  | `dependencies`  | `devDependencies`              | `peerDependencies`                        |
| ------------------------------------------------ | --------------- | ------------------------------ | ----------------------------------------- |
| Needed at runtime                                | yes             | no                             | yes                                       |
| Installed when someone installs **your package** | yes             | **no**                         | npm 7+ installs it if missing (see below) |
| Who picks the version                            | you             | you                            | **the app that uses your package**        |
| Typical examples                                 | `express`, `pg` | `jest`, `typescript`, `eslint` | `react` (in a React UI library)           |

```json
{
  "dependencies":    { "express": "^4.19.0" },
  "devDependencies": { "jest": "^29.0.0" },
  "peerDependencies": { "react": "^18.0.0" }
}
```

---

## The first two, quickly

`devDependencies` are skipped in production:

```bash
npm ci --omit=dev      # typical Docker or server install: no jest, no typescript
```

Another point to remember: **the `devDependencies` of a package you install are never installed.** If you install `express`, you do not get express's test tools.

---

## peerDependencies, with real code

### The problem it solves

You write a library `my-ui-kit` with a button that uses React hooks:

```javascript
// my-ui-kit/Button.js
const { useState } = require('react');

function Button() {
  const [count, setCount] = useState(0);
  return /* ... */;
}
```

**Wrong way**, putting React in `dependencies`:

```json
{ "name": "my-ui-kit", "dependencies": { "react": "^18.0.0" } }
```

The app installs it. Now there can be **two copies of React** in `node_modules`:

```
app/node_modules/react              ← the app's React
app/node_modules/my-ui-kit/node_modules/react   ← the library's own React
```

React keeps its internal state in **one module instance**. Your component calls the library's React, but the app renders with the app's React, so the two don't agree. This is the classic error:

> `Invalid hook call. Hooks can only be called inside the body of a function component.`

**Right way**, using `peerDependencies`:

```json
{
  "name": "my-ui-kit",
  "peerDependencies": { "react": "^18.0.0" },
  "devDependencies":  { "react": "^18.3.0" }
}
```

This says: "I need React 18, but I won't bring my own. **Use the app's React.**" Note that `react` also appears in `devDependencies`, so that you can run your own tests while developing the library. (This is the common pattern.)

Now there is **one** copy:

```
app/node_modules/react        ← shared by the app and my-ui-kit
app/node_modules/my-ui-kit
```

**The rule of thumb:** use `peerDependencies` when your package must **share one instance** with the app, or when it **plugs into** a host. React libraries, Express/Fastify plugins and ESLint or Babel plugins all work this way.

---

### What npm actually does (I tested this with npm 10)

I made a fake host/library/dependency (like react) `zz-host` (created two versions 1.4.0 and 2.0.0) and a custom plugin/library that has `"peerDependencies": { "zz-host": "^1.0.0" }`.

```json
// zz-plugin's package.json  (same as my-ui-kit)
{
  "name": "zz-plugin",
  "peerDependencies": { "zz-host": "^1.0.0" }
}
```

**Case A: the app has host 2.0.0.** This is the version conflict:

```bash
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error Found: zz-host@2.0.0
npm error Could not resolve dependency:
npm error peer zz-host@"^1.0.0" from zz-plugin@1.0.0
```

The install **fails**. It does not quietly give you a broken app.

**Case B: the app has host 1.4.0.** The install succeeds, and the plugin uses the **app's** copy:

```
plugin sees host version 1.4.0
```

**Case C: the app installs only the plugin and has no host.** npm 7+ **tries to install the missing peer automatically**. (My run only failed because the sandbox was offline and the fake package isn't on the registry.)

---

### Version history, which interviewers like

- **npm 3 to 6:** only printed a **warning** for a missing or wrong peer, so you could end up broken at runtime.
- **npm 7 and newer:** installs missing peers automatically, and **errors with `ERESOLVE`** on conflicts.
- Escape hatches: `--legacy-peer-deps` (old behaviour, ignores peers) and `--force`. Use them only as a last resort, because you're accepting a possibly broken tree.
- **`peerDependenciesMeta`** with `"optional": true` makes a peer optional. For example, a library that works with or without `pg`.

---

## Decision guide: where does X go?

| Situation                                                 | Put it in                                               |
| --------------------------------------------------------- | ------------------------------------------------------- |
| My app needs `express` to run                             | `dependencies`                                          |
| My app uses `jest` or `eslint` for tests                  | `devDependencies`                                       |
| My library needs `react`, and the app must share one copy | `peerDependencies` (plus `devDependencies` for testing) |
| My library uses a small helper like `lodash` internally   | `dependencies`                                          |

**Common mistake:** putting build tools in `dependencies`. They get installed in production and bloat your Docker image. The reverse mistake is also bad: runtime code in `devDependencies` crashes in production with `Cannot find module`.

---

## 20-second interview answer

> "`dependencies` are needed at runtime and are installed with the package. `devDependencies` are only for development, such as tests and builds, and are not installed for consumers or with `--omit=dev`. `peerDependencies` say 'the host app must provide this', so my library shares the app's single instance instead of bundling its own. Think of React hooks and plugin systems. Since npm 7, missing peers are auto-installed and version conflicts fail with `ERESOLVE`."

**Quick check:** your library does `require('express')` to register a middleware. Where should `express` go, and why? Answer in one line, or say **"next"** for the next question.