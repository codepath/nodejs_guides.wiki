
## Middleware

### `async/await`

Using [`express-then`](https://www.npmjs.com/package/express-then), middleware can (should) be written using `async` functions:

```node
// Old-way: Callback-based middleware with promises
app.get('/', (req, res, next) => {
    let promise = foo()
    .then(bar)
    .then(()=>{
        res.end()
    })

    nodeify(promise, next)
}))

// Better: Rewritten with express-then
app.get('/', then(async (req, res) => {
  await foo()
  await bar()
 
  res.end()
}))
```

## References

- [How to Write Middleware for Express](https://stormpath.com/blog/how-to-write-middleware-for-express-apps/?utm_source=nodeweekly&utm_medium=email) (Basic, Comprehensive)