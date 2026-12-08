## Q20. When is Node.js a good choice, and when is it a bad one?

🧠 **Remember forever:** *Node.js is a great **waiter** but a poor **chef**.*
A waiter can handle many tables because the kitchen does the cooking. If the waiter starts cooking, every table waits.

### Interview answer (say this first)
> "Node.js is a good choice for **I/O-bound**, high-concurrency applications, because it uses an **event loop** with **non-blocking I/O**. It's a poor choice for **CPU-bound** work on the main thread, because JavaScript runs on a **single thread**, so one heavy computation blocks all other requests."

### Key terms
- **I/O-bound:** most time is spent *waiting* (database, network, files).
- **CPU-bound:** most time is spent *calculating*.
- **Non-blocking I/O:** Node starts an operation, handles other work, and runs your callback when the result is ready.

### Why (deeper level)
- Your JavaScript runs on **one main thread** (V8).
- **libuv** handles async work:
  - **Network I/O** uses the OS's async mechanisms (epoll, kqueue, IOCP).
  - **File system, `dns.lookup`, async `crypto` functions like `pbkdf2`, and `zlib`** use the **libuv thread pool** (default size 4).
- Waiting doesn't occupy the main thread, but calculating does.

### ✅ Good choice
- REST and GraphQL APIs, including normal CRUD apps
- Real-time apps: chat, notifications, live tracking (WebSockets)
- Streaming and large file uploads (data is processed in chunks)
- API gateways, BFF (Backend for Frontend), microservices
- Server-side rendering, and teams wanting one language across frontend and backend

### ❌ Bad choice
- Image or video processing
- Heavy mathematical calculations, ML model training
- Large report or PDF generation, huge synchronous data transformations
- Hard real-time systems, where garbage collection pauses are unacceptable

### Code examples

**Good: I/O-bound**
```js
app.get('/users/:id/dashboard', async (req, res, next) => {
  try {
    // Both queries run concurrently; the main thread stays free while waiting
    const [user, orders] = await Promise.all([
      db.getUser(req.params.id),
      db.getOrders(req.params.id),
    ]);
    res.json({ user, orders });
  } catch (err) {
    next(err);
  }
});
```

**Bad: CPU-bound (blocks the event loop)**
```js
app.get('/heavy', (req, res) => {
  let count = 0;
  for (let i = 0; i < 5e9; i++) count++;
  res.json({ count });
});

app.get('/health', (req, res) => res.send('ok')); // stuck while the loop runs
```

**Fix: Worker Threads**
```js
const express = require('express');
const { Worker, isMainThread, parentPort, workerData } = require('node:worker_threads');

if (isMainThread) {
  const app = express();

  const runInWorker = (n) =>
    new Promise((resolve, reject) => {
      const worker = new Worker(__filename, { workerData: n });
      worker.once('message', resolve);
      worker.once('error', reject);
      worker.once('exit', (code) => {
        if (code !== 0) reject(new Error(`Worker exited with code ${code}`));
      });
    });

  app.get('/heavy', async (req, res, next) => {
    try {
      res.json({ count: await runInWorker(5e9) });
    } catch (err) {
      next(err);
    }
  });

  app.get('/health', (req, res) => res.send('ok')); // stays responsive

  app.listen(3000);
} else {
  let count = 0;
  for (let i = 0; i < workerData; i++) count++;
  parentPort.postMessage(count);
}
```
In production, use a **worker pool** (e.g. Piscina), because creating a worker per request is expensive.

### How to handle CPU work in a Node system
| Option                                        | Use when                                                |
| --------------------------------------------- | ------------------------------------------------------- |
| **Worker Threads**                            | CPU-heavy JavaScript inside the same process            |
| **Child process**                             | Running an external program (e.g. FFmpeg)               |
| **Job queue** (BullMQ + Redis)                | The task can finish later, in a separate worker process |
| **Separate service** (Go, Rust, Java, Python) | Compute is a major part of the system                   |

### 🎯 Senior-level traps
- **"Does `async/await` make CPU work non-blocking?"** No. A heavy loop inside an `async` function still blocks.
- **"Does clustering solve it?"** Only partly. **Cluster** runs multiple processes to use multiple cores, but a heavy request still blocks the process handling it.
- **"Is Node single-threaded?"** JavaScript execution is single-threaded by default, but the Node process uses multiple threads.
- **"Is Node bad for relational databases?"** No, that's a myth. Database queries are I/O.

### Closing line for the interview
> "I choose Node when the server mostly **waits**. When it mostly **computes**, I move that work to worker threads, a job queue, or a service in a better-suited language."

Send the next question.