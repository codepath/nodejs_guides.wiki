##Overview
[Express](http://npmjs.com/package/express) is a framework for building web apps and services in Node.js. Currently the [most starred package](https://www.npmjs.com/browse/star) in npm, at its most basic level, Express is an abstraction layer over Node's core [`http` module](https://nodejs.org/api/http.html), allowing for simpler routing. 

###Hello World
From the [Express example](http://expressjs.com/starter/hello-world.html):
```node
let express = require('express');
let app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

let server = app.listen(3000, () => {
  let port = server.address().port;

  console.log(`Example app listening on port ${port}`);
});
```
The variable `app` is assigned to an invocation of the `express` module, which provides convenience methods for performing different HTTP requests. In this example, any request for the root path (`/`) on port `3000` sends the message 'Hello World!' to the browser.

###Routing
[Express routes](http://expressjs.com/guide/routing.html) are highly composable, but always defined using this structure: `SERVER.VERB(PATH, HANDLER)`

  - `SERVER`: the variable name for the app (`app` above)
  - `VERB`: any HTTP verb (get, put, etc.)
  - `PATH`: URI path
  - `HANDLER`: one or more callbacks executed when path is pinged

The `app.get` example above is about as simple as routing with Express gets, but before accounting for personalized business logic, all operations look largely the same:
```node
app.get('/users/:id?', (req, res) => {
  // if an id parameter is provided, retrieve specific user data from DB, otherwise retrieve all user data
  // ...
  res.json(userData)
})

app.post('/user', (req, res) => {
  // create a new user entry in DB from form data
  // ...
  res.send('User created')
})

app.put('/user/:id', (req, res) => {
  // update specified user entry in DB
  // ...
  res.send('User updated')
})

app.delete('/user/:id', (req, res) => {
  // remove user from DB
  // ...
  res.send('User deleted')
})
```

The callback comes with the original `request` object as well as a `response`. Express provides a number of [methods](http://expressjs.com/4x/api.html#res) for handling the response, such as the above `res.send` and `res.json`. The latter is a convenience method that automatically sets the response status to `200` and `Content-Type` header to `application/json`, as well as running `JSON.stringify` on the given object.

**If no response method is called, the process will hang and eventually time out.**

###Rendering
Express makes it easy to use [template engines](http://expressjs.com/guide/using-template-engines.html) for rendering data in your views. 
```node
app.get('/', (req, res) => {
  res.render('index.ejs', { title: 'Main Page', message: 'Hello world!'});
});
```
Then in `views/index.ejs` we can write:
```html
<html>
  <head>
  	<title><%= title %></title>
  </head>
  <body>
  	<h1><%= message %></h1>
  </body>
</html>
```
*Note*: The default template engine for Express is `jade`, which is why it is necessary to specify `.ejs` in the path above. To avoid having to provide the extension, you can override the default engine with:
```node
app.set('view engine', 'ejs')
```

##Middleware
Before a request reaches its final handler, it can pass through any number of stacked functions that are executed along the way, called [middleware](http://expressjs.com/guide/using-middleware.html).
```node
app.use((req, res, next) => {
  console.log(`A ${req.method} request was made to ${req.url}`)
  next()
})
```
Declare a middleware function with `app.use` and supply a callback with the signature `(req, res, next)` parameters. **If `next` is not invoked, the request will not continue processing beyond the current middleware.** 

###Ordering
Middleware are invoked in the order they are added to the file, so it's important to note how functionality may be affected depending on placement.

To demonstrate the importance of ordering, first we'll `npm install` two modules: `body-parser` and `multiparty`. [Body-parser](https://www.npmjs.com/package/body-parser) is a middleware package for parsing form data that used to be bundled with Express, but was separated as part of making Express lighter weight and more unopinionated. [Multiparty](https://www.npmjs.com/package/multiparty) is another form data parser, though not technically middleware.

```node
let bodyParser = require('body-parser')
let multiparty = require('multiparty')

app.get('/stream', (req, res) => {
  let html = `<form action="/stream" enctype='multipart/form-data' method="post">
               <input type="text" name="name" placeholder="Enter your name"/>
               <input type="submit" value='Submit'>
              </form>`
               
  res.send(html)
})

app.post('/stream', (req, res) => {
  let form = new multiparty.Form();
                                             // Multiparty opens a ReadableStream and emits 'error' and 'part' events.
  form.parse(req, (err, fields, files) => {  // Providing a callback to form.parse sets autoFields and autoFiles to true,
  	res.send(`Hello, ${fields.name}`);       // and removes the need for listening for events.
  });
})

app.use(bodyParser()) // allows access to req.body property associated with form data

app.get('/parser', (req, res) => {
  let html = `<form action='/parser' method='post'>
               <input type='text' name='name' placeholder='Enter your name'>
               <input type='submit' value='Submit'>
              </form>`
               
  res.send(html)
})

app.post('/parser', (req, res) => {
  let name = req.body.name
  res.send(`Hello, ${name}`);
});
```
*Note*: The above tactic for serving static HTML is not recommended, and is only being used here for convenience.

If we tried using `req.body.name` in the POST to `/stream` we would get a TypeError saying `req.body` is undefined, because `bodyParser` hasn't been executed. Likewise, if in the `/parser` form we included `enctype='multipart/form-data'`, `req.body.name` would be undefined because `body-parser` *does not handle multipart bodies*.

###Route middleware

Middleware can be told to fire only when specific routes are requested by supplying a path:
```node
app.use('/specificPath', (req, res, next) => {
  console.log(`A ${req.method} request was made to ${req.url}`)
  next()
})
```
Now the app will only `use` this middleware when `/specificPath is pinged.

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

###Reusability and Composability in middleware
Like with any code, middleware should be made as composable and reusable as possible in order to keep your code DRY.

While the following example works, you'll recognize that it has some redundant functionality:
```node
app.get('/user/id', (req, res) => {
  let id = req.params.id
  User.get(id).then(user => {
    res.send('user ' + user.name)
  })
})

app.put('/user/:id', (req, res) => {
  let id = req.params.userId
  User.get(id).then(user => {
    user.update(req.body)
  })
})
```
Here is the same example taking advantage of middleware:
```node
let loadUser = (req, res, next) => {
  let id = req.params.id
  let promise = User.get(id).then(user => {
  	if (!user) throw new Error('invalid userId')
  	req.user = user
  })

  nodeify(promise, user);
}

app.get('/user/:id', loadUser, (req, res) => {
	res.send('user: ' + req.user.name)
})

app.put('/user/:id', loadUser, (req, res) => {
	res.user.update(req.body)
})
```
Instead of repeatedly writing out the functionality of `loadUser` in each endpoint that needs it, we can pass the request to it by including it as a handler. Furthermore, because it is invoked individually without `app.use` its placement won't affect other routes.

###Modularizing Routes and Middleware

In addition to being as reusable as possible, both routes and middleware should be made as modular as possible, to aid maintainability: 

**Route example**
```node
function getUsers(req, res, next) {
  // ...
}

function createUser(req, res, next) {
  // ...
}

module.exports = (app)=> {
  app.get('/users', getUsers)
  app.put('/user', createUser)
}
```
**Middleware example**
```node
module.exports = (req, res, next) => {
  req.someProperty = true
  next()
}
```
If used to their full potential, middleware will quickly fill up your server file. By modularizing your routes and middleware and requiring them separately, you can keep your files clean.

To aid modularizing your routes, see the [Express router](http://expressjs.com/guide/routing.html) (at the bottom of the page).

##Common middleware
  - [body-parser](https://www.npmjs.com/package/body-parser): Form data parser; provides `req.body` access
  - [cookie-parser](https://www.npmjs.com/package/cookie-parser): Similar to body-parser, creates `req.cookies` property
  - [morgan](https://www.npmjs.com/package/morgan): Request logger
  - [passport](https://www.npmjs.com/package/passport): Authentication middleware

## References

- [How to Write Middleware for Express](https://stormpath.com/blog/how-to-write-middleware-for-express-apps/?utm_source=nodeweekly&utm_medium=email) (Basic, Comprehensive)