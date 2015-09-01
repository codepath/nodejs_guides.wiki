# Error Handling

## `Error`

Use the `Error` constructor to create errors:

```node
let error = new Error('Some message')
```

When creating new errors, always be certain to maintain a reference to the original error:

```node
try {
    // ...
} catch(e) {
    let err = new Error('User friendly message...')
    err.originalError = e
    throw err
}
```
## `throw`

Anything can be thrown (`String`, `undefined`, `null`, `Buffer`), but use the `Error` constructor to ensure it has a stack trace:

```node
throw new Error('Some message...')
```

## `try/catch`

Use `try` and `catch` in `async` functions just as you would in synchronous code:

```node
async ()=>{
  try {
    // asynchronous code here
  } catch(e) {
    console.log(e.stack)
  }
}()
```

## `.catch(err =>{})`

When calling async functions, be certain to use `.catch()` if you're not calling await on them.

Example 1 (No need to use `.catch()`:

```node
// No need for .catch() because rejected promises will throw on await
await asyncFn()
```

Example 2 (Use `.catch()`:

```node
// Use .catch() because async functions catch their errors
asyncFn()
.catch(e => console.log(e.stack))
```
# `node-inspector` (with Babel)

Coming soon...

# Long Stack Traces

Use the [`trycatch`](https://www.npmjs.com/package/longjohn) module:

```node
require('trycatch').configure({'long-stack-traces': true})
```

# References

- [Debugging with Chrome DevTools via `node-inspector`](https://strongloop.com/strongblog/announcing-a-new-and-improved-node-js-debugger/) by StrongLoop (Basic)
- [Debugging with `node-inspector`](https://www.youtube.com/watch?v=03qGA-GJXjI) (Video)
- [Remote Web-client Debugging with Vorlon](http://vorlonjs.com/?utm_source=nodeweekly&utm_medium=email)
- Step debugging in the [Visual Studio Code](https://code.visualstudio.com/Docs/debugging), [IntelliJ](https://www.jetbrains.com/idea/help/running-and-debugging-node-js.html) & [WebStorm](https://www.jetbrains.com/webstorm/help/running-and-debugging-node-js.html) IDEs