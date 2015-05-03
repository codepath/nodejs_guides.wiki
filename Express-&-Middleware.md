
## Middleware

### `async/await`

Using [`express-then`](https://www.npmjs.com/package/express-then), middleware can (should) be written using `async` functions:

```node
// Callback-based middleware with promises
app.get('/', (req, res, next) => {
    let promise = foo()
    .then(bar)
    .then(()=>{
        res.end()
    })
    .catch(next)
}))

// Better (Route): Rewritten with express-then (error passed to next)
app.get('/', then(async (req, res) => {
    await foo()
    await bar()
    res.end()
}))

// Better (Middleware): Continue to next middleware
app.use(then(async (req, res, next) => {
    req.user = await db.findById(req.query.id)

    // Continue to next middleware
    next()
  
    // Optionally, do something else
    debugger('some message')
}))
```

*NOTE:* `next` ignores non-error arguments.

## References

- [How to Write Middleware for Express](https://stormpath.com/blog/how-to-write-middleware-for-express-apps/?utm_source=nodeweekly&utm_medium=email) (Basic, Comprehensive)