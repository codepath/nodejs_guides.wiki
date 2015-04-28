# Overview

The defining characteristic of node.js, and a primary reason for its success, is its asynchronous "non-blocking" [IO (input/output)](http://en.wikipedia.org/wiki/Input/output) APIs. In the case of JavaScript, asynchronous means the value will be processed at a later tick of the event loop:

```node
// Note, all of the below ignore errors

console.log(1)

// async/await version
async ()=>{
  console.log(await fs.promise.readdir(__dirname))
}()

// Promise version
fs.promise.readdir(__dirname)
  .then(files => console.log(files))
  
// Callback version
fs.readdir(__dirname, (err, files) => console.log(files))

console.log(2)

/* Output:
1
2
['index.js']
['index.js']
['index.js']
*/
```

# `async/await`
## Introduction
Async functions were added to JavaScript in ES7, giving us the ability to use a synchronous-style syntax for asynchronous programming.

Function marked with the `async` keyword, can use `await` within their body:

```node
async ()=> {
  console.log(await fs.promise.readdir(filename)) // ['index.js']
}
```

`await` pauses the execution of the current stack frame until the asynchronous operation (aka [`Promise`](http://guides.codepath.com/nodejs/Control-flow#promises)) resolves.
## `async`
The `async` keyword is used to create an asynchronous function.

```node
async ()=> {
  // ...
}
```
In almost every way, `async` functions behave exactly like regular functions. They can be passed arguments, `return` values, named, nested, invoked, [invoked immediately](http://en.wikipedia.org/wiki/Immediately-invoked_function_expression), inherit from `Function.prototype`, etc. However, they differ in a few ways. 

`async` functions:

- Catch errors thrown within their body
- Always return a [`Promise`](http://guides.codepath.com/nodejs/Control-flow#promises) that
  - Fulfills to the `return` value
  - Rejects to a thrown error
- Can use `await` within the shallow function body (not in nested functions)

```node
async function add(one, two) {
  await process.promise.nextTick()
  return one + two
}

let promise = add(1, 2)
promise.then(result => console.log(result)) // 3
```

## `await`
Use `await` to wait for a [`Promise`](http://guides.codepath.com/nodejs/Control-flow#promises) and its resolution value:

```node
async ()=>{
  let filenames = await fs.promise.readdir(__dirname)
  console.log(filenames) // ['index.js']
}()
```
If the promise fails, an error will be thrown instead:

```node
async ()=>{
  let filenames = await fs.promise.readdir(' does not exist')
}().catch(e => console.log(e)) // Error: ENOENT: no such file or directory
```

Further, `await` conveniently allows us to use language control-flow features like `for`, `if` and `try/catch` when writing asynchronous code:

```node
async function ls(dirPath) {
  let stat = await fs.promise.stat(dirPath)
  if (!stat.isDirectory()) return [dirPath]
  
  let filenames = []
  for (let name of await fs.promise.readdir(dirPath)) {
    let result = await ls(path.join(dirPath, name))
    filenames.push(...result)
  }
  return filenames
}

async ()=> {
  try {
    console.log(await ls(__dirname))
  } catch(e) {
    console.log(e.stack)
  }
}()
```

# Promises
## Introduction
In ES6, idiomatic asynchronous JavaScript APIs will use the [`Promise` API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). JavaScript Promises are a language-supported alternative to node.js callbacks.

```node
fs.promise.readFile(__filename).then(result => ..., err => ...)
```

Promises make many of the same guarantees as callbacks, but are self-enforcing. Because of this, you will never need to enforce any components of the [Promises A+ spec](https://promisesaplus.com). You need only remember to return them:

```node
readFile(name) {
  let promise = fs.promise.readFile(path.join(__dirname, name))
  return promise
}

readFile('README.md').then(result => console.log(result))
```

## `.then(onFulfilled, onRejected)`

The primary promise API is `.then(result=>{}, err=>{})`.

```node
fs.promise.readFile(__filename)
  .then(
  	result => console.log(String(result)),
  	err => console.log(err.stack)
  )
```

Additional details:

1. Both `onFulfilled` and `onRejected` are optional
  - `onFulfilled` takes the `result`
  - `onRejected` takes the `error`
  - Either `onFulfilled` or `onRejected` will be called, **never both**
  - `onFulfilled` or `onRejected` will be called **only once**
1. `.then()` returns a new `Promise` that
  - Fulfills to the return value of `onFulfilled` or `onRejected`
  - Rejects to error thrown (and caught) in `onFulfilled` or `onRejected`
1. `.then()` will skip to the next corresponding `onFulfilled` or `onRejected` if one is not passed

*Note:* You'll find many similarities to the **Callback Contract**.

```node
Promise.resolve(1)
  .then(res => ++res)
  .then(res => ++res)
  .then(console.log) // 3
  
// Short-circuit example
Promise.reject(new Error('fail'))
  .then(() => console.log('hello')) // Never executes
  .then(null, err => err.message) // Convert rejection to fulfillment
  .then(console.log) // 'fail'
```

Checkout the Nodeschool.io [Promise It Won't Hurt](https://github.com/stevekane/promise-it-wont-hurt) Workshopper to get more comfortable with Promises.

## `.catch(onRejected)`
`.catch(onRejected)` is a short-hand for `.then(null, onRejected)`

## `Promise.all([promises])`
Convert an array of promises to a single promise that fulfills if all the promises fulfill, or fails if any of the promises fail.

```
let promises = [Promise.resolve(1), Promise.resolve(2)]
Promise.all(promises)
  .then(console.log) // 1, 2
  
  
let promises = [Promise.resolve(1), Promise.reject(new Error('fail')]
Promise.all(promises)
  .then(console.log) // Never executes
  .catch(console.log) // 'fail'
```

*Noted:* We will use `Promise.all` to wait on promises in parallel. This is especially useful when combined with `await`:

```node
async function ls(dirPath) {
  let stat = await fs.promise.stat(dirPath)
  if (!stat.isDirectory()) return [dirPath]
  
  let promises = []
  for (let name of await fs.promise.readdir(dirPath)) {
    // Run recursive ls in parallel
    promises.push(ls(path.join(dirPath, name)))
  }
  // Wait for them in parallel
  return _.flatten(await promises)
}

async ()=> {
  try {
    console.log(await ls(__dirname))
  } catch(e) {
    console.log(e.stack)
  }
}()
```

# Callbacks (aka Errbacks)

## Introduction
The node.js core APIs, by default, use callbacks.

*Note:* Node.js callbacks are sometimes referred to as "errbacks", "error-backs", "node-backs" or ["error-first callbacks"](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/) to denote the specific flavor of callbacks in node.js.

**Simple Description:**

1. A function passed as the last argument to an async API
1. Takes 2 arguments: `(err, result) => ...`


```node
fs.readFile(__filename, (err, result) => ... )
```

Simple right? But beware, [**"Here be dragons!"**](http://en.wikipedia.org/wiki/Here_be_dragons)

## Callback Contract

When writing callbacks, there are numerous unenforced implicit expectations.

Here is the complete **Callback Contract**:

1. Passed as the last argument
1. Takes 2 arguments:
  - The first argument is an error
  - The second argument is the result
  - Non-idiomatic callbacks may pass >1 result
1. Never pass both
1. `error instanceof Error === true`
1. Must never excecute on the same tick of the event loop
1. Return value is ignored
1. Must not throw / must pass resulting error to any available callback
1. Must be called only once

**Whenever you write a callback, you must remember to follow all of the above requirements or else difficult to debug bugs may occur!**

You will quickly find this to be both tedious and error-prone. As such, callbacks are by definition [anti-patterns](http://en.wikipedia.org/wiki/Anti-pattern#Definition) and are highly discouraged despite their mass adoption.

# Control-flow Design Patterns
When dealing with asynchronous operations, sometimes you must wait on the previous operation's result. Other times, you do not. Sometimes you only care about the end result of a chain of operations. Below are examples of how to handle these scenarios.

## Serial
Executing 3 tasks in series:

```node
// async/await
async ()=>{
  let a = await one()
  let b = a + await two()
  let c = b + await three()
  console.log(c / 2)
}()

// promises
one()
  .then(a => two().then(res => res + a))
  .then(b => three().then(res => res + b))
  .then(c => console.log(c / 2))
  
// callbacks + async package
async.waterfall([
  (callback) => one(callback),
  (a, callback) => two((err, res) => callback(err, res + a)),
  (b, callback) => three((err, res) => callback(err, res + b)),
  (c, callback) => console.log(c / 2)
])
```

## Parallel
Executing 3 tasks in parallel:

```node
// async/await
async ()=>{
  let [a, b, c] = await Promise.all([
    one(),
    two(),
    three()
  ])
  console.log(a + b + c)
}()

// promises + bluebird (for .spread)
Promise.all([
  one(),
  two(),
  three()
]).spread((a, b, c) => console.log(a + b + c))
  
// callbacks + async package
async.parallel([
  (callback) => one(callback),
  (callback) => two(callback),
  (callback) => three(callback)
], (err, res) => console.log(res[0] + res[1] + res[2]))
```

## Branch
Branch is a term used to describe an independent chain of control-flow the results in a single value / outcome. Branches tend to correlate will with moving logic to separate functions.

```node
// async/await
async ()=>{
  // some stuff in series
  let promiseX = async()=>{
    let a = await one()
    let b = await two()
    return await three()
  }
  let promiseY = fs.promise.readdir(__dirname)
  
  // some stuff in parallel
  let [x, y] = await Promise.all([promiseX, promiseY])
  console.log(x + y)
}()

// promises
// some stuff in series
let promiseX = one()
  .then(a => two())
  .then(b => three())
let promiseY = fs.promise.readdir(__dirname)

// some stuff in parallel
let [x, y] = await Promise.all([promiseX, promiseY])
console.log(x + y)

// callbacks + async package
// some stuff in parallel
async.parallel([
  (callback) => {
    // some stuff in series
    async.waterfall([
      (callback) => one(callback),
      (a, callback) => two(callback),
      (b, callback) => three(callback)
    ], callback)
  },
  (callback) => fs.readdir(callback)
], (err, res) => console.log(res[0] + res[1]))
```