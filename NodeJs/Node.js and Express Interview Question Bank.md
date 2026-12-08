# Node.js and Express Interview Question Bank

Dec 8, 2026 · @Anish Kumar

## How to use this sheet

This sheet has the questions only; answers come after you confirm the list. Ask by number, such as "answer Q43".

- ★ means asked very often. Do these first.
- (S) means senior-level depth.
- Each section starts with the terms you should be able to define in one or two lines.
- Q numbers are theory, P numbers are output questions, D numbers are coding drills, M numbers are machine coding problems.

Study Node.js, Express and coding side by side:

| Stage | Theory            | Express in parallel    | Hands-on             |
| ----- | ----------------- | ---------------------- | -------------------- |
| 1     | Sections 1 and 2  | Routing basics         | JavaScript drills    |
| 2     | Section 3         | Middleware and errors  | Async drills         |
| 3     | Sections 4 and 5  | Rest of section 6      | Node core drills     |
| 4     | Sections 7 and 8  | Auth and rate limiting | Express drills       |
| 5     | Sections 9 and 10 | Testing and deployment | Timed machine coding |

Prepare answers for Express 5, the [default on npm since March 2025](https://expressjs.com/en/blog/2025-03-31-v5-1-latest-release), and know how Express 4 differs. Node.js 22, 24 and 26 are the [LTS lines](https://nodejs.org/en/about/previous-releases) as of December 2026.

## 1. JavaScript core

**Terms:** execution context, call stack, hoisting, temporal dead zone, scope, lexical scope, closure, this, prototype, coercion, shallow and deep copy, higher-order function, currying, debounce, throttle, iterator, generator.

- **Q1** ★ How are var, let and const different?
- **Q2** ★ What is hoisting, and what is the temporal dead zone?
- **Q3** ★ What is a closure? Where would you use one in a backend?
- **Q4** ★ How is the value of this decided? What changes with arrow functions?
- **Q5** How are call, apply and bind different?
- **Q6** ★ How does prototypal inheritance work? What does class do underneath?
- **Q7** What does new do, step by step?
- **Q8** How are == and === different? How does type coercion work?
- **Q9** How do you deep copy an object? What are the limits of spread, JSON and structuredClone?
- **Q10** How are null and undefined different?
- **Q11** Compare map, filter, reduce and forEach. Why does forEach not wait for async code?
- **Q12** When do you use Map, Set, WeakMap and WeakRef?
- **Q13** What are iterators and generators?
- **Q14** What are higher-order functions and currying?
- **Q15** ★ How are debounce and throttle different?

## 2. Node.js fundamentals and modules

**Terms:** runtime, V8, libuv, single thread, event-driven, non-blocking I/O, REPL, process, global object, module, CommonJS, ES module, module cache, npm, semantic versioning, lock file.

- **Q16** ★ What is Node.js? How is it different from JavaScript in a browser?
- **Q17** ★ What do V8 and libuv each do? Draw the Node.js architecture.
- **Q18** ★ Is Node.js single-threaded? Explain precisely.
- **Q19** ★ What is non-blocking, event-driven I/O?
- **Q20** When is Node.js a good choice, and when is it a bad one? [Answer](./Question%20Bank%20Answers/Q20%20When%20is%20Node.js%20a%20good%20choice,%20and%20when%20is%20it%20a%20bad%20one.md)
- **Q21** What are global objects? What replaces \_\_dirname and \_\_filename in ES modules?
- **Q22** What is the process object? Explain env, argv and exit codes.
- **Q23** ★ How are CommonJS and ES modules different? [Answer](./Question%20Bank%20Answers/Q23%20How%20are%20CommonJS%20and%20ES%20modules%20different.md)
- **Q24** ★ How are module.exports and exports different? [Answer](./Question%20Bank%20Answers/Q24%20How%20are%20module.exports%20and%20exports%20different.md)
- **Q25** ★ How does require() find a module, and how does caching work? [Answer](./Question%20Bank%20Answers/Q25%20How%20does%20require%28%29%20find%20a%20module,%20and%20how%20does%20caching%20work.md)
- **Q26** What is the module wrapper function?
- **Q27** What happens with circular dependencies?
- **Q28** Can require() load an ES module? How does dynamic import() work?
- **Q29** What do package.json and package-lock.json do?
- **Q30** ★ Compare dependencies, devDependencies and peerDependencies.
- **Q31** What is semantic versioning? What do ^ and \~ mean?
- **Q32** How is npm ci different from npm install? What is npx?
- **Q33** What do newer Node.js versions give you built in? Think fetch, test runner, watch mode, env files, TypeScript type stripping and the permission model.

## 3. Async programming and the event loop

**Terms:** synchronous, asynchronous, blocking, callback, error-first callback, callback hell, promise, async/await, event loop, phase, tick, macrotask, microtask, thread pool, starvation.

- **Q34** ★ How is blocking code different from non-blocking code?
- **Q35** What is an error-first callback?
- **Q36** What is callback hell, and how do you fix it?
- **Q37** ★ What is a promise? What are its states?
- **Q38** ★ Compare Promise.all, allSettled, race and any.
- **Q39** ★ How does async/await work underneath?
- **Q40** ★ How do you run tasks in series, in parallel and with a concurrency limit?
- **Q41** What does util.promisify do?
- **Q42** How do you cancel or time out an async task? What is AbortController?
- **Q43** ★ What is the event loop? Explain each phase.
- **Q44** ★ What are microtasks and macrotasks? In what order do they run?
- **Q45** ★ Compare process.nextTick, Promise.then, setImmediate and setTimeout 0.
- **Q46** (S) How can nextTick or microtasks starve I/O?
- **Q47** ★ What is the libuv thread pool? Which tasks use it? What is UV\_THREADPOOL\_SIZE?
- **Q48** (S) Why does network I/O not use the thread pool?
- **Q49** ★ (S) What blocks the event loop? How do you detect and fix it?

## 4. Events, buffers, streams and files

**Terms:** event, listener, EventEmitter, binary data, encoding, buffer, stream, chunk, readable, writable, duplex, transform, backpressure, highWaterMark, piping.

- **Q50** ★ What is EventEmitter? Explain on, once, emit and off.
- **Q51** Are listeners called synchronously or asynchronously?
- **Q52** What happens when an error event has no listener?
- **Q53** What does the MaxListenersExceeded warning mean?
- **Q54** ★ What is a Buffer, and why does Node.js need it?
- **Q55** How are Buffer.alloc and Buffer.allocUnsafe different?
- **Q56** ★ What are streams? Give an example of each of the four types.
- **Q57** ★ (S) What is backpressure, and how is it handled?
- **Q58** ★ Why prefer pipeline() over pipe()?
- **Q59** What are flowing and paused modes?
- **Q60** What is object mode?
- **Q61** ★ How would you process a 10 GB file on a machine with little memory?
- **Q62** Compare readFile, createReadStream and the fs/promises API.
- **Q63** How are path.join and path.resolve different?

## 5. HTTP, processes, scaling and errors

**Terms:** HTTP, request-response cycle, header, keep-alive, TLS, WebSocket, child process, worker thread, cluster, IPC, load balancer, vertical and horizontal scaling, operational error, programmer error, graceful shutdown.

- **Q64** ★ How do you create an HTTP server without a framework?
- **Q65** What happens between typing a URL and getting a response?
- **Q66** What is keep-alive, and what does an HTTP agent do?
- **Q67** Compare HTTP/1.1, HTTP/2 and HTTPS.
- **Q68** Compare polling, long polling, Server-Sent Events and WebSockets.
- **Q69** ★ Compare spawn, exec, execFile and fork.
- **Q70** ★ Compare child processes, worker threads and cluster.
- **Q71** ★ How do you handle CPU-heavy work?
- **Q72** (S) How do threads share data? Explain MessageChannel and SharedArrayBuffer.
- **Q73** How does clustering work? What happens to in-memory sessions?
- **Q74** What does a process manager such as PM2 do?
- **Q75** ★ How do you handle errors in sync code, callbacks, promises and streams?
- **Q76** ★ (S) How are operational errors and programmer errors different?
- **Q77** ★ How should you handle uncaughtException and unhandledRejection?
- **Q78** ★ (S) How do you shut down gracefully? What are SIGTERM and SIGINT?
- **Q79** (S) What is AsyncLocalStorage used for?

## 6. Express.js

**Terms:** framework, route, route parameter, query string, request, response, middleware, next, router, body parser, error handler, static file, CORS, cookie, session.

- **Q80** ★ What is Express, and why use it over the http module?
- **Q81** ★ What is middleware? Name the types.
- **Q82** ★ What does next() do? What about next(err) and next('route')?
- **Q83** ★ Why does middleware order matter?
- **Q84** Compare app.use, app.get and app.all.
- **Q85** ★ Compare req.params, req.query and req.body.
- **Q86** What is express.Router, and when do you use it?
- **Q87** What do express.json, express.urlencoded and express.static do?
- **Q88** Compare res.send, res.json, res.end and res.sendFile.
- **Q89** What causes "Cannot set headers after they are sent"?
- **Q90** ★ How does error-handling middleware work? Why does it take four arguments?
- **Q91** ★ What changed in Express 5, especially for async errors and route paths?
- **Q92** How do you handle unknown routes (404)?
- **Q93** ★ (S) How do you structure a large app into routes, controllers, services and repositories?
- **Q94** ★ How do you validate request input?
- **Q95** How do you handle file uploads, including very large files?
- **Q96** ★ What is CORS? What is a preflight request?
- **Q97** How do cookies and sessions work in Express?
- **Q98** How do you add request logging and a request ID?
- **Q99** What are app.locals and res.locals for?
- **Q100** What do trust proxy, compression and helmet do?
- **Q101** (S) Compare Express with Fastify and NestJS.

## 7. API design, authentication and security

**Terms:** REST, resource, safe method, idempotent method, status code, authentication, authorization, session, JWT, access token, refresh token, OAuth 2.0, RBAC, hashing, salting, encryption, rate limiting.

- **Q102** ★ What makes an API RESTful?
- **Q103** ★ Compare PUT and PATCH. Which HTTP methods are idempotent?
- **Q104** ★ Which status codes must you know? Compare 401 and 403, 400 and 422, 502 and 504.
- **Q105** Compare offset and cursor pagination.
- **Q106** How do you version an API?
- **Q107** (S) What is an idempotency key?
- **Q108** Compare REST, GraphQL and gRPC.
- **Q109** ★ How are authentication and authorization different?
- **Q110** ★ Compare session-based and token-based authentication.
- **Q111** ★ What is inside a JWT? Is it encrypted?
- **Q112** ★ (S) How do refresh tokens work? How do you revoke a JWT?
- **Q113** Where should a browser store tokens?
- **Q114** How does the OAuth 2.0 authorization code flow with PKCE work?
- **Q115** ★ How do you store passwords? Compare hashing and encryption.
- **Q116** How would you design role-based access control?
- **Q117** ★ How do you prevent SQL and NoSQL injection?
- **Q118** ★ What are XSS and CSRF, and how do you stop them?
- **Q119** (S) What are SSRF, path traversal and prototype pollution?
- **Q120** What is ReDoS?
- **Q121** ★ How do you implement rate limiting? Compare the algorithms.
- **Q122** How do you manage secrets and check npm packages for risks?
- **Q123** (S) How do you verify an incoming webhook?

## 8. Databases, caching and queues

**Terms:** index, transaction, ACID, isolation level, connection pool, ORM, ODM, normalization, replication, sharding, cache hit and miss, TTL, eviction, producer, consumer, dead-letter queue.

- **Q124** ★ How do you choose between PostgreSQL and MongoDB?
- **Q125** ★ What is connection pooling? How do you size a pool?
- **Q126** ★ What is an index? When does it hurt? What is a compound index?
- **Q127** ★ How do you find and fix a slow query?
- **Q128** ★ What are ACID properties and isolation levels?
- **Q129** (S) Compare optimistic and pessimistic locking.
- **Q130** ★ What is the N+1 query problem?
- **Q131** Compare an ORM, a query builder and raw SQL.
- **Q132** (S) How do you change a database schema with no downtime?
- **Q133** In MongoDB, when do you embed or reference? What is the aggregation pipeline?
- **Q134** Compare replication and sharding.
- **Q135** ★ What is Redis used for? Name its main data types.
- **Q136** ★ Explain cache-aside, write-through and write-behind.
- **Q137** (S) How do you handle cache invalidation and cache stampede?
- **Q138** ★ Why use a message queue? Compare BullMQ, RabbitMQ and Kafka.
- **Q139** (S) What is at-least-once delivery? How do you make a consumer idempotent?

## 9. Performance, testing and deployment

**Terms:** latency, throughput, p95 and p99, stack, heap, garbage collection, memory leak, profiling, unit test, integration test, end-to-end test, mock, stub, spy, CI/CD, container, health check, observability.

- **Q140** ★ How does memory work in Node.js? Compare stack and heap.
- **Q141** (S) How does V8 garbage collection work?
- **Q142** ★ What causes memory leaks, and how do you find one?
- **Q143** ★ (S) Your API became slow in production. How do you debug it?
- **Q144** How do you profile CPU use? What is event loop lag?
- **Q145** How do you load test an API?
- **Q146** What are heap snapshots and --max-old-space-size for?
- **Q147** ★ Compare unit, integration and end-to-end tests.
- **Q148** Compare mocks, stubs and spies.
- **Q149** How do you test an Express API with Supertest and Jest or node:test?
- **Q150** What is structured logging?
- **Q151** (S) Compare logs, metrics and traces.
- **Q152** ★ How do you write a good Dockerfile for a Node.js app?
- **Q153** Compare liveness and readiness checks.
- **Q154** (S) How do you deploy with zero downtime?
- **Q155** What goes into a CI/CD pipeline?
- **Q156** How do you manage configuration across environments?

## 10. System design and senior-level questions

**Terms:** stateless service, monolith, microservice, API gateway, CAP theorem, eventual consistency, timeout, retry, backoff, circuit breaker, idempotency, dependency injection.

- **Q157** ★ Monolith or microservices: how do you decide?
- **Q158** ★ How would you scale a Node.js app from 100 to 100,000 requests per second?
- **Q159** Compare direct service calls with event-driven communication.
- **Q160** ★ Explain timeouts, retries, exponential backoff and circuit breakers.
- **Q161** What are the saga and outbox patterns?
- **Q162** What are the CAP theorem and eventual consistency?
- **Q163** ★ Which design patterns do you use in Node.js? Think singleton, factory, observer, strategy, middleware and repository.
- **Q164** What are dependency injection and the SOLID principles?
- **Q165** ★ Design a URL shortener.
- **Q166** Design a notification system.
- **Q167** Design a rate limiter shared across many servers.
- **Q168** Design large file upload and processing.
- **Q169** Design a real-time chat.
- **Q170** Design a service that calls an LLM API, with streaming, timeouts, retries and cost control.
- **Q171** ★ Tell me about the hardest production bug you fixed.
- **Q172** Tell me about a design decision you would change now.
- **Q173** How do you review code and mentor junior developers?

## 11. Predict the output

Write your guess and the reason before running each one. Run them as CommonJS files; some orders differ in ES modules.

**P1** ★ Event loop order

```javascript
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
process.nextTick(() => console.log('D'));
console.log('E');
```

**P2** ★ async/await order

```javascript
async function one() { console.log(1); await two(); console.log(2); }
async function two() { console.log(3); }
console.log(4);
one();
console.log(5);
```

**P3** ★ Timers inside an I/O callback

```javascript
const fs = require('node:fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
```

**P4** ★ var and let in loops

```javascript
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i));
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j));
```

**P5** The value of this

```javascript
const user = {
  name: 'Asha',
  hi() { return this.name; },
  yo: () => this?.name,
};
const hi = user.hi;
console.log(user.hi(), user.yo());
console.log(hi());
```

**P6** Module exports

```javascript
// a.js
exports.x = 1;
module.exports = { y: 2 };
exports.z = 3;

// main.js
console.log(require('./a'));
```

**P7** ★ try/catch with a timer

```javascript
try {
  setTimeout(() => { throw new Error('boom'); }, 0);
} catch (err) {
  console.log('caught');
}
```

**P8** EventEmitter timing

```javascript
const { EventEmitter } = require('node:events');
const bus = new EventEmitter();
bus.on('ping', () => console.log(1));
console.log(2);
bus.emit('ping');
console.log(3);
```

**P9** ★ forEach with async

```javascript
const wait = (v) => new Promise((r) => setTimeout(() => r(v), 10));
[1, 2].forEach(async (n) => console.log(await wait(n)));
console.log('done');
```

**P10** Promise chain

```javascript
Promise.reject(new Error('x'))
  .then(() => console.log(1))
  .catch(() => console.log(2))
  .then(() => console.log(3))
  .finally(() => console.log(4));
```

**P11** ★ Express middleware order, for one GET / request

```javascript
app.use((req, res, next) => {
  console.log(1);
  next();
  console.log(2);
});
app.get('/', (req, res) => {
  console.log(3);
  res.send('ok');
  console.log(4);
});
```

## 12. Hand-coding drills

Type each one from a blank file without copying. A drill is done when you can write it twice, a few days apart, with no help.

### JavaScript

- [ ] **D1** ★ debounce
- [ ] **D2** ★ throttle
- [ ] **D3** ★ Deep clone, including circular references
- [ ] **D4** Flatten a nested array without flat()
- [ ] **D5** groupBy
- [ ] **D6** curry
- [ ] **D7** ★ memoize
- [ ] **D8** Your own bind

### Async

- [ ] **D9** ★ Your own Promise.all, then allSettled
- [ ] **D10** Your own promisify
- [ ] **D11** sleep, and a timeout wrapper for any promise
- [ ] **D12** ★ Retry with exponential backoff
- [ ] **D13** ★ Run N tasks with at most K at a time
- [ ] **D14** An async job queue with priority

### Node.js core

- [ ] **D15** ★ EventEmitter from scratch
- [ ] **D16** ★ Read a large file line by line and count words
- [ ] **D17** Convert CSV to JSON with a Transform stream
- [ ] **D18** Walk a folder tree recursively
- [ ] **D19** CRUD server using only the http module
- [ ] **D20** Move a CPU-heavy task to a worker thread
- [ ] **D21** Graceful shutdown on SIGTERM

### Express

- [ ] **D22** ★ CRUD API with a router, controller and service
- [ ] **D23** Request logger with a request ID
- [ ] **D24** ★ Validation middleware
- [ ] **D25** ★ Custom error class and central error handler
- [ ] **D26** ★ JWT login, refresh and role check
- [ ] **D27** ★ Rate limiter middleware, in memory and then in Redis
- [ ] **D28** Pagination, filtering and sorting
- [ ] **D29** Streaming file upload and download
- [ ] **D30** Response caching middleware with TTL
- [ ] **D31** API tests with Supertest

## 13. Machine coding round problems

A strong solution runs, validates input, handles errors, separates layers and has at least a few tests. Build the must-haves first, using in-memory storage unless the interviewer asks for a database. Times are suggested practice limits.

| Problem                           | Must have                               | Stretch                          | Minutes |
| --------------------------------- | --------------------------------------- | -------------------------------- | ------- |
| **M1** ★ Task manager API         | CRUD, validation, filtering, pagination | Auth, tests                      | 60      |
| **M2** ★ URL shortener            | Create, redirect, expiry                | Click analytics, custom alias    | 60      |
| **M3** ★ Rate limiter             | Per-user limit, 429 response            | Two algorithms, Redis            | 60      |
| **M4** ★ Auth service             | Signup, login, refresh, logout          | Roles, password reset            | 90      |
| **M5** ★ LRU cache with TTL       | get, set, eviction, expiry              | HTTP API, O(1) proof             | 45      |
| **M6** Job queue                  | Workers, retries, status                | Priority, dead-letter queue      | 90      |
| **M7** Pub-sub system             | Subscribe, publish, unsubscribe         | Replay, delivery retries         | 60      |
| **M8** E-commerce cart and orders | Stock check, place order                | No overselling, idempotency key  | 120     |
| **M9** Seat booking               | List, hold, confirm                     | Hold expiry, concurrent requests | 120     |
| **M10** Expense splitter          | Groups, expenses, balances              | Settle up with fewest payments   | 90      |
| **M11** File upload service       | Upload, list, download                  | Size limits, resumable upload    | 90      |
| **M12** Real-time chat            | Rooms, send, history                    | Presence, scaling with Redis     | 120     |
