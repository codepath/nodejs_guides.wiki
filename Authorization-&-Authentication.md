# Overview

When discussing Authentication and Authorization, we'll typically use the shorthand "auth" to refer to both. For understanding the difference, there are [many resources out there](https://www.google.com/search?client=safari&rls=en&q=authentication+vs+authorization&ie=UTF-8&oe=UTF-8), but we'll borrow from the simplest, a [StackOverflow question](http://stackoverflow.com/questions/6556522/authentication-versus-authorization):

**Authentication**
```
The process of ascertaining that somebody really is who he claims to be.
Authentication = login + password (who you are)
```

**Authorization**
```
Rules that determine who is allowed to do what.
Authorization = permissions (what you are allowed to do)
E.g. Adam may be authorized to create and delete databases, while Usama is only authorized to read.
```

We'll be using the popular [`passport`](http://passportjs.org/guide/) for auth. See [here](http://toon.io/understanding-passportjs-authentication-flow/), for a general overview of Passport's auth flow. In general, the Passport guides are your best bet, but we'll provide some common examples.

# Examples

## Local Authentication

```node
// Packages used: express, passport, passport-local, songbird, bcrypt, nodeify, mongoose and async/await

// Setup
let app = express()
// Use the passport middleware to enable passport
app.use(passport.initialize())

passport.use(new LocalStrategy({
  // Use "email" field instead of "username"
  usernameField: 'email'
}, (email, password, callback) => {
    nodeify(async ()=> {
      // Send an error message to be displayed on the client
      if (!email) return [false, {message: 'Invalid email.'}]

      email = email.toLowerCase()
      // Lookup user by email address
      let user = await User.findOne({email}).exec()

      // Show error if the email does not match any users
      if (!user) return [false, {message: 'Invalid email.'}]
      // Show error if the hashed password does not match the stored hash
      if (!await bcrypt.promise.compare(password, user.password)) {
        return [false, {message: 'Invalid password.'}]
      }

      // Return value will be set to req.user
      return user
    }(), callback, {spread: true})
}))
// Require authentication on a given route
app.post('/foo', passport.authenticate('local'), route)

app.listen(8000)
```

## Session Support (aka Persistent Login)

To the above, you'll need to add session support:

```node
Packages used: cookie-parser, express-session
// Read cookies, required for sessions
app.use(cookieParser('ilovethenodejs'))
// In-memory session support, required by passport.session()
app.use(session({
  secret: 'ilovethenodejs',
  resave: true,
  saveUninitialized: true
}))
// Enable passport persistent sessions
app.use(passport.session())
```

Also, `passport.session()` requires us to implement the following 2 functions:

```node
passport.serializeUser(function(user, callback) {
  // Serialize req.user to a value stored in the session
  callback(null, user.id)
})

passport.deserializeUser(function(id, callback) {
  // Use the serialized value to set req.user to the same user
  nodeify(User.findById(id).exec(), callback)
})
```

## A Typical Login Route

Finally, you'll probably want to render a login page so that users can login using the above persistent session support. To do so, we'll add body parsing for form submission, rendering, a login route, and a pass a few more options to `passport.authenticate()`:

```node
// Packages used: connect-flash
// Get POST/PUT body information (e.g., from html forms)
app.use(bodyParser.json())
app.use(bodyParser.urlencoded({ extended: true }))
// Use ejs for templating
app.set('view engine', 'ejs')
// Add flash message support
app.use(flash())

// Render login page and display warning message
app.get('/login', (req, res) => {
  res.render('login.ejs', {message: req.flash('error')})
})

// Redirect to the profile when a truthy value
// is returned from the LocalStrategy auth callback
app.post('/foo', passport.authenticate('local', {
  successRedirect: '/profile',
  failureRedirect: '/login',
  // Required to pass message from local auth callback
  failureFlash: true
}))
```



