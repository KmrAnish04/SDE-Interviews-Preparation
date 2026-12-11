# **1. Truthy vs Falsy Values**

In JavaScript, every value is either **truthy** or **falsy** when evaluated in a Boolean context (like `if`, `&&`, `||`).

- **Truthy:** Values that behave like `true`.
- **Falsy:** Values that behave like `false`.

### **Complete list of falsy values**

There are only **8 falsy values** in JavaScript:

| Value       | Meaning                      |
| ----------- | ---------------------------- |
| `false`     | Boolean false                |
| `0`         | Zero                         |
| `-0`        | Negative zero                |
| `0n`        | BigInt zero                  |
| `""`        | Empty string                 |
| `null`      | Intentional absence of value |
| `undefined` | Value not assigned           |
| `NaN`       | Not a Number                 |

**Important:** `document.all` is a legacy browser exception that also behaves as falsy.

### **Common truthy values**

Everything else is truthy, including:

```
"hello"       // Non-empty string
"0"           // String zero
"false"       // String false
[]            // Empty array
{}            // Empty object
function() {} // Function
-1            // Negative number
Infinity      // Infinity
```

**Interview trick:**

```
if ([]) {
    console.log("Hello"); // Executes
}
```

Remember: Empty arrays and empty objects are truthy in JavaScript.

# **2. Short-Circuit Evaluation**

Short-circuit evaluation means **JavaScript stops evaluating an expression as soon as the final result is already determined.**

There are two important operators:

### **A. Logical OR (**`||`**)**

- Returns the first truthy value.
- If all values are falsy, returns the last value.

```
console.log(0 || "Hello" || "World");
// "Hello"
```

Once JavaScript finds `"Hello"` (truthy), it stops evaluating.

### **B. Logical AND (**`&&`**)**

- Returns the first falsy value.
- If all values are truthy, returns the last value.

```
console.log("Hello" && 100 && "World");
// "World"
```

All values are truthy, so it returns the last value.

**Important interview point:** `&&` and `||` do not necessarily return Boolean values. They return one of the actual operands.

# **3. Difference Between&#x20;**`||`**&#x20;and&#x20;**`??`

Both operators provide fallback values, but they behave differently.

| (OR)                               | (Nullish Coalescing)                          |
| ---------------------------------- | --------------------------------------------- |
| Uses fallback for any falsy value. | Uses fallback only for `null` or `undefined`. |
| Checks truthiness.                 | Checks nullish values.                        |


### **Example**

```js
let age = 0;

console.log(age || 18); // 18
console.log(age ?? 18); // 0
```

**Why?**

- `||` considers `0` falsy, so it returns `18`.
- `??` only considers `null` and `undefined` missing, so it returns `0`.

### **When to use what?**

- Use `||` when all falsy values should trigger the default.
- Use `??` when only `null` or `undefined` should trigger the default.

**Interview tip:** Prefer `??` when `0`, `false`, and `""` are valid values and should not be replaced.

# **4. Logical Assignment Operators (**`&&=`**,&#x20;**`||=`**,&#x20;**`??=`**)**

Logical assignment operators combine logical operators with assignment.

### **A. OR Assignment (**`||=`**)**

Assigns a new value only if the existing value is falsy.

```js
let name = "";

name ||= "John";

console.log(name); // John
```

### **B. AND Assignment (**`&&=`**)**

Assigns a new value only if the existing value is truthy.

```js
let age = 25;

age &&= 30;

console.log(age); // 30
```

If `age` were `0`, it would remain `0`.

### **C. Nullish Assignment (**`??=`**)**

Assigns a new value only if the existing value is `null` or `undefined`.

```js
let username = null;

username ??= "Guest";

console.log(username); // Guest
```

If `username` were `0`, `false`, or `""`, it would remain unchanged.

### **Quick comparison**

\| Operator | Assignment happens when |\
\|---|---|\
\| `||=` | Value is falsy |\
\| `&&=` | Value is truthy |\
\| `??=` | Value is `null` or `undefined` |

## **Final Interview Revision**

Remember these four lines:

1. **Truthy/Falsy:** JavaScript treats values as true or false in Boolean contexts. Only 8 standard falsy values.
2. `||`**:** Returns the first truthy value.
3. `&&`**:** Returns the first falsy value.
4. `??`**:** Returns the right-hand value only when the left-hand value is `null` or `undefined`.

And remember:

- `||=` → Assign if falsy.
- `&&=` → Assign if truthy.
- `??=` → Assign if null or undefined.

**Most important interview question:** Why would you use `??` instead of `||`?

Answer: Because `??` preserves valid falsy values like `0`, `false`, and empty strings, whereas `||` replaces them.