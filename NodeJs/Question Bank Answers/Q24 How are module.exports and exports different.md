## `module.exports` vs `exports`

🧠 **Remember:** *`module.exports` is the **house**. `exports` is only a **note with its address**. `require()` always goes to `module.exports`, whatever the note says.*

### Interview answer
> "`module.exports` is what `require()` actually returns. `exports` is a local variable that initially **references the same object**. Adding properties through either one works, but **reassigning `exports`** breaks the reference, so nothing assigned that way is exported."

### Why (under the hood)
Node wraps every CommonJS file in a **module wrapper** function:
```js
(function (exports, require, module, __filename, __dirname) {
  // your code
});
```
Simplified, this is what happens:
```js
const module = { exports: {} };
const exports = module.exports;   // same object, two names
// (in real Node, exports is a parameter, so it can be reassigned)

runYourCode(exports, require, module);

return module.exports;            // only this is returned
```

### Code examples
**✅ Adding properties: both work**
```js
exports.add = (a, b) => a + b;
module.exports.sub = (a, b) => a - b;
// require() gives { add, sub }
```

**❌ Reassigning `exports`: fails**
```js
exports = { add };     // now points to a new object
// require() gives {}
```
Reasoning: Initially, both module.exports and exports variables point to the same object, so if you reassisn any of them to
a new value now both have diff. reference.
```
Start:
module.exports ──┐
                 ├──► {}          (object A)
exports ─────────┘

After  exports = { add }:
module.exports ─────► {}          (object A)  ← require() returns this
exports ────────────► { add }     (object B)  ← nobody returns this
```
See it in code:
```js
// math.js
const add = (a, b) => a + b;
exports = { add };

console.log(exports);        // { add: [Function: add] }
console.log(module.exports); // {}

// app.js
const math = require('./math');
console.log(math);           // {}
math.add(2, 3);              // TypeError: math.add is not a function
```

OR
```js
module.exports = { a: 1 };  // module.exports moves to a new object
exports.b = 2;              // exports is still on the old one
// require() gives { a: 1 }
```

**✅ Reassigning `module.exports`: works**
```js
module.exports = { add };

module.exports = class UserService {};  // exporting a single class
```

**✅ Replace and keep both in sync**
```js
exports = module.exports = function greet() { return 'hi'; };
exports.version = '1.0';   // works, same object again
```

### Most asked: what's the output?
```js
// quiz.js
exports.a = 1;
module.exports.b = 2;
module.exports = { c: 3 };
exports.d = 4;

// app.js
console.log(require('./quiz'));
```
**Output: `{ c: 3 }`**

`a` and `b` were added to the **old** object, which got replaced. `d` was also added to the old object, because `exports` still points to it.

### 🎯 Senior-level points
- At the top level of a CommonJS file, `this === exports === module.exports` is true **initially**.
- **Assign `module.exports` synchronously.** If you do it inside a `setTimeout` or callback, code that already called `require()` holds the old object.
- **Circular dependency trap:** if `a.js` requires `b.js`, and `b.js` requires `a.js` back, `b` gets A's **unfinished** exports. If `a.js` later **replaces** `module.exports`, `b` still holds the old empty object.
- **Caching:** `require()` caches the module, so every importer gets the **same object**. A change made by one is visible to the others.
- **ES modules have neither.** They use `export` and `export default`.

### Closing line
> "`exports` is a shortcut for adding properties. When I want to export a single function, class or object, I use `module.exports`."




## Why have both?
**They don't do exactly the same thing.**

| | `exports` | `module.exports` |
|---|---|---|
| Add properties | ✅ | ✅ |
| Replace the whole export | ❌ | ✅ |
| What it is | A shortcut variable | The real export value |

- **Why `exports` exists:** the original **CommonJS specification** defined only `exports`, where you add your functions as properties. It's also shorter to write.
- **Why `module.exports` exists:** Node added it so a file can export **a single function, class or any other value** in place of the object.

```js
exports = class User {};         // ❌ changes only the local variable
module.exports = class User {};  // ✅ Node can see this
```

Node can read `module.exports` after your file runs because it's a **property on the `module` object**, which Node holds. It can't see where you've reassigned your local `exports` variable.

**Could we have only one?** Yes, `module.exports` alone would be enough. `exports` is there for **convenience and compatibility**, and lots of existing code depends on it.

🧠 **Remember:** *`module.exports` is **necessary**. `exports` is **convenient**.*

### Interview line
> "`exports` is a shorthand reference to the initial `module.exports` object. `module.exports` is what actually gets returned, so I need it whenever I replace the entire export."