<!-- Q.1 -->
<details>
<summary><strong>Q:1 What is Node.js?</strong></summary>
Node.js is a runtime environment that lets you run JavaScript outside the browser. It is built on Chrome's V8 engine and uses an event-driven (like "When this word done, run this function"), non-blocking (It starts the work and move on without waiting for its completion) I/O (talking to something outside your code: file, database, network) model.
</details>

<!-- Q.2 -->
<details>
<summary><strong>Q:2 Is Node.js single-threaded?</strong></summary>
Your JavaScript runs on one main thread, but Node also uses background threads (libuv thread pool, 4 by default) for some work like file operations and password hashing.
</details>

<!-- Q.3 -->
<details>
<summary><strong>Q:3 How does one thread handle thousands of requests?</strong></summary>
It doesn't wait for slow work. It hands it off, and the event loop runs the callback when the result is ready.
</details>

<!-- Q.4 -->
<details>
<summary><strong>Q:4 How Does Node.js Work?</strong></summary>

Node.js runs JavaScript on a **single main thread**. **V8** executes synchronous code on the **call stack**. Async I/O and timers go to **libuv**. For **network I/O**, libuv relies on the **OS**, using epoll on Linux, kqueue on macOS and IOCP on Windows. For **async file system work, `dns.lookup`, `pbkdf2`, `scrypt` and `zlib`**, it uses its **thread pool**, 4 threads by default. **Timers** are tracked by libuv itself.

When work completes, its callback is queued, and the **event loop** runs it when the call stack is free. After the main script and after each callback, Node runs **`process.nextTick`** callbacks first, then **promise** callbacks."

![alt text](imgs/nodejs-working.png)

### Some code examples 
```js
const fs = require('fs');   // CommonJS

console.log('A');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('B'), 0);
  setImmediate(() => console.log('C'));
  Promise.resolve().then(() => console.log('D'));
  process.nextTick(() => console.log('E'));
});

console.log('F');
```
Output: A → F → E → D → C → B

| Output | Why |
| --- | --- |
| A, F	| Sync code runs first
| E	| The file callback runs in poll, then nextTick goes first |
| D	| The promise queue is next |
| C	| Check phase comes right after poll |
| B	| Timers phase comes in a later loop turn |

## When do microtasks run?

Since Node 11, microtasks are drained after each callback, not after each phase. So if one timer callback schedules a promise, it runs before the next timer callback. process.nextTick runs first, then promises
| NodeJs Version | When microtask queue run |
| --- | --- |
| Before Node 11 | Between phases, so all ready timeouts ran first |
| Node 11 and later | After each timer, immediate and I/O callback, like browsers |


```
Main script (sync code)
      ↓
Microtasks: all nextTick, then all promises
      ↓
Event loop starts
      ↓
Run ONE callback from the current phase
      ↓
Microtasks again: nextTick, then promises
      ↓
Next callback (same phase, or the next phase)
      ↓
...repeat
```
Proof
```js
// CommonJS
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise inside timeout 1'));
}, 0);

setTimeout(() => console.log('timeout 2'), 0);

Promise.resolve().then(() => console.log('main promise'));

console.log('main sync');
```
Output:
```
main sync
main promise
timeout 1
promise inside timeout 1
timeout 2
```

microtask queue is drained after each callback, not after the whole phase. This applies to Node 11 and later.
```
TIMERS PHASE
  timeout 1 → drain microtasks
  timeout 2 → drain microtasks
  timeout 3 → drain microtasks
        ↓
POLL PHASE
  I/O callback 1 → drain microtasks
  I/O callback 2 → drain microtasks
```
A microtask never interrupts a running callback. The callback finishes first, then the microtasks run.

Proof
```js
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise 1'));
}, 0);

setTimeout(() => {
  console.log('timeout 2');
  Promise.resolve().then(() => console.log('promise 2'));
  process.nextTick(() => console.log('tick 2'));
  console.log('timeout 2 end');
}, 0);

setTimeout(() => console.log('timeout 3'), 0);
```
Output
```
timeout 1
promise 1
timeout 2
timeout 2 end
tick 2
promise 2
timeout 3
```

</details>

<!-- Q.5 -->
<details>
<summary><strong>Q.5 What is the Event Loop?</strong></summary>
The event loop is the mechanism, provided by libuv, that lets Node.js do non-blocking I/O with a single JavaScript thread. It picks up callbacks of completed async work, phase by phase, and runs them on the call stack. Microtasks are drained after each callback. In this way synchronous and asynchronous I/O code runs parallerly.
In simple words, It's a loop that keeps asking: "Is any finished work waiting for its callback to run?" If yes, it runs it. It runs on the main thread, not on a separate one.
</details>

<!-- Q.6 -->
<details>
<summary><strong>Q.6 Why is Node.js single-threaded?</strong></summary>
Node.js is single-threaded because it's based on the asynchronous, non-blocking nature of JavaScript. This design makes it simpler to develop and maintain, and it allows Node.js to handle many concurrent requests efficiently.
</details>

<!-- Q.7 -->
<details>
<summary><strong>Q.7 If Node.js is single-threaded, then how does it handle concurrency?</strong></summary>
Node.js is single-threaded, but it can handle concurrency efficiently through its event-driven, non-blocking I/O model.

- Node.js uses a single-threaded event loop to handle requests.
- I/O operations run asynchronously, so other tasks continue without blocking.
- Completed tasks add callbacks to a queue, which the event loop executes.
</details>

<!-- Q.8 -->
<details>
<summary><strong>Q.8 What is the libuv?</strong></summary>
libuv is a C library that is used to abstract non-blocking I/O operations to a consistent interface across all supported platforms. It provides mechanisms to handle file system, DNS, network, child processes, pipes, signal handling, polling and streaming. It also includes a thread pool for offloading work for some things that can't be done asynchronously at the operating system level.
</details>

<!-- Q.9 -->
<details>
<summary><strong>Q.9 What is the V8 Engine?</strong></summary>
V8 is Google's open-source JavaScript and WebAssembly engine, written in C++, used in Chrome and Node.js. It compiles and executes JavaScript, manages the call stack and heap, and does garbage collection.

How it runs your code:
```
JavaScript code
      ↓
Parser → AST (tree form of your code)
      ↓
Ignition → bytecode, and runs it
      ↓  (code that runs often, called "hot")
TurboFan → optimized machine code
      ↓  (if assumptions break)
Deoptimize → back to bytecode
```

This is JIT (Just-In-Time) compilation: compiling while the program runs. Newer V8 versions also have middle tiers, Sparkplug and Maglev.

### V8 Memory management (Garbage Collection)
| Area | Stores | Cleaned by |
| -- | --- | --- |
| Young generation |	New, short-lived objects | Scavenge (fast, frequent)
| Old generation |	Objects that survive | Mark-Sweep-Compact (less frequent)

Most objects die young. So V8 splits the heap into two main areas, cleans the new objects often, and the old ones less often.
```
New object
    ↓
YOUNG GENERATION   ← cleaned often (Scavenge)
    ↓  survives 2 cleanups
OLD GENERATION     ← cleaned less often (Mark-Sweep-Compact)
```
</details>


<!-- Q.10 -->
<details >
<summary><strong>Q.10 Node.js Memory Management and Garbage Collection</strong></summary>

## 1. Who manages memory in Node.js?
The V8 engine manages JavaScript memory automatically: it allocates it, and its garbage collector (GC) frees it. You don't free memory by hand, but you can still cause leaks.

Every value goes through 3 steps:
1.  <strong>Allocate</strong>: memory is reserved when you create a value.
2.  <strong>Use</strong>: your code reads and writes it through references.
3.  <strong>Release</strong>: once nothing can reach it, GC may reclaim it.

<strong>One rule to remember:</strong> reachable means alive. Unreachable means garbage.

## 2. Where does data live?
Function calls use the stack, objects live in the V8 heap, and Buffer data sits outside that heap.

![alt text](image.png)

| Area | What it holds | How it is freed 
| --- | --- | --- |
| Call stack | Function frames, local values, references | Automatically when the function returns |
| Young generation | Newly created objects | Minor GC, often and fast |
| Old generation | Objects that survived two young collections | Major GC, less often |
| Large object space | Objects too big for a normal heap page | By GC, without being copied around |
| Code space | Compiled machine code | Managed by V8 |
| Outside the heap | Buffer and ArrayBuffer bytes, native memory | After the owning JavaScript object is collected, or by the native code |

## 3. What happens from the first line to the last?
Memory is allocated as lines run, and an object stays alive as long as something can still reach it.
```js
const cache = new Map();                      // 1

function createUser(name) {
  const age = 25;
  const user = { name, age };
  return user;
}

let u = createUser('Anish');                  // 2
cache.set('u1', u);                           // 3
u = null;                                     // 4

function makeCounter() {
  let count = 0;
  return () => ++count;
}
const counter = makeCounter();                // 5

const file = Buffer.alloc(10 * 1024 * 1024);  // 6
cache.delete('u1');                           // 7
```

| Step | What happens in memory |
| --- | --- |
| Start | The process starts, V8 sets up the heap and stack, and your code is parsed and compiled |
| 1 | A Map object is created on the heap, and `cache` refers to it |
| 2 | A stack frame is created for `createUser`. The object survives the return because `u` refers to it |
| 3 | The Map now also refers to the object |
| 4 | `u` lets go, but the object stays alive through `cache` |
| 5 | `makeCounter` returns, but `count` survives because the returned function uses it |
| 6 | A small Buffer object is on the heap, and its 10 MB of bytes are outside it |
| 7 | Nothing refers to the user object now, so a later GC can reclaim it |
| End | When no pending work remains, the process exits and the operating system takes back its memory |

## 4. How does garbage collection work?
GC frees heap objects that can no longer be reached. You don't free memory manually.
V8 uses a generational collector: a frequent minor GC for new objects and a less frequent major GC for the whole heap [(V8 blog)](https://v8.dev/blog/trash-talk).

<strong>Reachability and roots: </strong>
GC starts from roots, such as the execution stack and the global object. It follows every reference from there. Anything it can reach is kept.

<strong>Why two generations?</strong>
The generational hypothesis: most objects die young. Cleaning a small young area often is cheaper than scanning everything each time.

<strong>Minor GC (Scavenge): young generation</strong>
1.  New objects are allocated in the nursery.
2.  The young generation is split into two halves, called semi-spaces. One half is kept empty.
3.  During a scavenge, live objects are copied from From-Space to To-Space.
4.  An object surviving its first GC is now intermediate.
5.  An object surviving a second GC is promoted to the old generation.
6.  References are updated to the new addresses, and the two spaces swap roles.
Dead objects are never copied, so the cost depends mainly on how many objects survive. V8 also tracks references from old objects to young ones (using write barriers), so it need not scan the whole old generation.

<strong>Major GC (Mark-Compact): whole heap</strong>
|Phase| What it does|
|---|---|
| Mark | Finds every object reachable from the roots |
| Sweep | Records the gaps left by dead objects in free lists, for reuse |
| Compact | Moves live objects out of some badly fragmented pages. Not every page is compacted |

You will also hear the name <strong>Mark-Sweep-Compact</strong>. It refers to these three phases.

<strong>Pauses and Orinoco: </strong>
Stop-the-world means JavaScript pauses while GC works on the main thread. Orinoco is the name of V8's project to reduce that cost.

| Technique | Meaning | Is JavaScript paused? |
| --- | --- | --- |
| Parallel | Main and helper threads share GC work | Yes, but for less time |
| Incremental | Main thread does GC in small slices | In short bursts |
| Concurrent | Helper threads do GC in the background | No, JavaScript keeps running |

Today's scavenge runs in parallel. A major GC marks concurrently, then has a pause to finish marking and compact. Sweeping can continue in the background.

<strong>When does GC run?</strong>
<br>
V8 decides. Minor GC runs when young space fills up. Major GC is triggered as the heap approaches a limit that V8 adjusts dynamically.

## 5. What is a memory leak?
A memory leak is memory you no longer need but can still reach, so GC cannot free it.

| Cause | Example | Fix | 
| --- | --- | --- |
| Global data that only grows | Pushing every request into a global array | Keep it local, or set a size limit |
| Cache without limits | A Map used as a cache forever | LRU cache or expiry time (TTL), or Redis |
| Event listeners added repeatedly | Calling `emitter.on()` inside each request | `once()`, or `off()` with the same function |
| Timers never cleared | `setInterval` holding data | `clearInterval` when done |
| Closures holding large data | A long-lived function that uses a big array | Keep only the values you need |
| Promises that never settle | Waiting forever while something still references them | Add timeouts |

Node prints a `MaxListenersExceededWarning` when one event gets more than 10 listeners by default. Treat it as a possible leak.

A leak you can run
```js
const http = require('node:http');
const data = [];

http.createServer((req, res) => {
  data.push(new Array(1_000_000).fill('leak')); // never removed
  const { heapUsed } = process.memoryUsage();
  res.end(`heapUsed: ${Math.round(heapUsed / 1024 / 1024)} MB`);
}).listen(3000);
```
Refresh http://localhost:3000 several times and the number keeps rising.

## 6. How do you find memory problems in a project?

**Confirm the growth first, then compare heap snapshots to find what is holding the objects.**

### Symptoms

| What you see | Likely cause |
| --- | --- |
| `JavaScript heap out of memory` | A leak, or too much data loaded at once |
| `Maximum call stack size exceeded` | Very deep or endless recursion. This is the stack, not the heap |
| Container exits with code 137 | The process was force-killed, often for exceeding the memory limit |
| `rss` grows but `heapUsed` is stable | Check Buffers, native add-ons or fragmentation |
| Slow responses and high CPU | Frequent or long garbage collection |

### Read `process.memoryUsage()`

| Field | Meaning ([Node.js docs](https://beta.docs.nodejs.org/process/memoryUsage)) |
| --- | --- |
| `rss` | Resident Set Size: memory of the process held in RAM, including code and C++ objects |
| `heapTotal` | Memory of the V8 heap |
| `heapUsed` | Part of the V8 heap in use |
| `external` | C++ objects bound to JavaScript objects |
| `arrayBuffers` | ArrayBuffers and all Buffers. Already included in `external` |

### Debugging steps

1. **Watch the trend.** Memory normally goes up and down. In a leak, the low point after GC keeps rising.
2. **Trace GC** with `node --trace-gc app.js` ([guide](https://nodejs.org/learn/diagnostics/memory/using-gc-traces)).
3. **Open DevTools** with `node --inspect app.js`, then visit `chrome://inspect`.
4. **Take a snapshot**, use the suspected feature for a while, then take another.
5. **Compare them** in the Memory tab using the Comparison view. Look for large positive deltas.
6. **Check retainers** to see which reference keeps the objects alive.
7. **Fix and repeat** the same load to confirm.

### Reading a GC trace line

`Scavenge 2.4 (3.2) -> 2.0 (4.2) MB, 0.5 / 0.0 ms ... allocation failure`

- `Scavenge` is the GC type.
- `2.4 -> 2.0` is heap used before and after, in MB. Totals are in brackets.
- `0.5 ms` is time spent in GC.
- `allocation failure` is why it ran: space was needed. It is not a crash.

Frequent Mark-Sweep (also shown as Mark-Compact) runs that free very little suggest a leak.

### Ways to take a heap snapshot

```javascript
require('node:v8').writeHeapSnapshot(); // built in, no package needed
```

- From DevTools, in the Memory tab.
- On a signal: `node --heapsnapshot-signal=SIGUSR2 app.js` (suits Linux and macOS).

**Warning:** a snapshot stops the main thread, possibly for over a minute. It can roughly double heap memory and crash the app ([guide](https://nodejs.org/en/learn/diagnostics/memory/using-heap-snapshot)). Protect any endpoint that triggers one.

### Useful flags

| Flag | What it does |
| --- | --- |
| `--max-old-space-size=2048` | Sets the old generation limit in MB |
| `--max-semi-space-size=64` | Enlarges young generation semi-spaces, in MB. Fewer minor GCs, more memory |
| `--trace-gc` | Prints GC activity |
| `--expose-gc` | Allows `global.gc()`, mainly for debugging |

Raising the limit helps real high usage, but only delays a leak. In a container, keep it below the container's memory limit and leave room for memory outside the heap.

### Write memory-friendly code

- Use streams, with `pipeline()`, for large files instead of reading them whole.
- Paginate large database results.
- Put a size limit or TTL on every cache.
- Remove listeners and timers when their work ends.

## 7. Which common claims are wrong or oversimplified?

**Several popular statements need a correction before you repeat them in an interview.**

| Claim | Correct version |
| --- | --- |
| Closures have their own memory area | Captured variables live on the heap |
| Primitives always live on the stack | A simplification. It depends on the value and how V8 stores it |
| V8 only uses mark-and-sweep | It has a minor GC (Scavenge) and a major GC (Mark-Compact) |
| Setting a variable to `null` frees memory | It removes one reference. GC runs later, if nothing else refers to the object |
| Circular references cause leaks | Not if they are unreachable from the roots |
| All global variables are leaks | They stay alive for a long time. The problem is data you no longer need, or that keeps growing |
| `clinic flame` shows memory usage | Flame is for CPU profiling. The memory tool is `clinic heapprofiler` |
| Use Clinic.js without caveats | Its README says it [is not actively maintained](https://awesome.ecosyste.ms/projects/github.com%2Fclinicjs%2Fnode-clinic), so results may be inaccurate |
| You need the `heapdump` package | `v8.writeHeapSnapshot()` is built in since Node v11.13.0 |

## 8. What will the interviewer ask?

**Start with this answer, then go deeper only when asked.**

> V8 manages memory using a call stack for function calls and a heap for objects. The heap is generational: a frequent minor GC copies surviving young objects, and objects that survive twice move to the old generation, which is cleaned by Mark-Compact. GC frees only unreachable objects, so leaks come from references we forget, such as unbounded caches or listeners. I find them by watching memory and comparing heap snapshots.

| Question | Short answer |
| --- | --- |
| Stack vs heap? | The stack holds function frames and is freed on return. The heap holds objects and is cleaned by GC |
| What are GC roots? | Starting points such as the execution stack and global object |
| Why generational GC? | Most objects die young, so cleaning young space often is cheap |
| Minor vs major GC? | Minor cleans the young generation by copying. Major marks, sweeps and compacts the whole heap |
| What is stop-the-world? | JavaScript pauses while GC works on the main thread |
| Parallel vs concurrent? | Parallel shares work during a pause. Concurrent works while JavaScript runs |
| Can you force GC? | With `--expose-gc` and `global.gc()`, mainly for debugging |
| Map vs WeakMap? | Map keeps keys alive. WeakMap does not |
| Where are Buffers stored? | Their bytes are outside the V8 heap |
| How do you detect a leak? | Rising memory after GC, then snapshot comparison and retainers |
| How do you handle a huge file? | Stream it, respecting backpressure |
| Does clustering share memory? | No. Each cluster process has its own memory and heap |
| And worker threads? | Each has its own V8 heap. They can share bytes through `SharedArrayBuffer` |

### Scenario: memory climbs in production

> First I confirm the trend in monitoring and check whether heap or memory outside the heap is growing. I correlate it with recent releases and traffic. Then I reproduce it under load, compare two heap snapshots and follow the retainers. After the fix I run the same load again.

## 9. Quick revision

**Allocate, reference, become unreachable, get collected.**

- Stack: calls. Heap: objects. Outside the heap: Buffer bytes.
- Young generation: Scavenge. Old generation: Mark, Sweep, Compact.
- Nursery, then intermediate, then old.
- Reachable means alive.
- Leak means a forgotten reference.
- Debug: watch, snapshot, compare, check retainers, fix, retest.

## Sources

- [V8: Trash talk, the Orinoco garbage collector](https://v8.dev/blog/trash-talk) (2019, so V8 internals may have changed since)
- [Node.js: Understanding and tuning memory](https://nodejs.org/en/learn/diagnostics/memory/understanding-and-tuning-memory)
- [Node.js: Using heap snapshot](https://nodejs.org/en/learn/diagnostics/memory/using-heap-snapshot)
- [Node.js: Tracing garbage collection](https://nodejs.org/learn/diagnostics/memory/using-gc-traces)
- [Node.js: process.memoryUsage()](https://beta.docs.nodejs.org/process/memoryUsage)
- [Clinic.js README, mirrored](https://awesome.ecosyste.ms/projects/github.com%2Fclinicjs%2Fnode-clinic)
- Articles you shared: [dev.to](https://dev.to/imsushant12/advanced-memory-management-and-garbage-collection-in-nodejs-4i51) and [namastedev](https://namastedev.com/topics/node/how-does-memory-management-work-in-nodejs)

On Node v22, tests confirmed the Map, WeakMap, circular reference and Buffer behaviour, plus the growth pattern of the leak. They also produced both error messages for stack and heap exhaustion.
</details>




