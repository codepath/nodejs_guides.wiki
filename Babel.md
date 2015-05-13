##Overview
As their homepage says: [Babel](http://babeljs.io/) is a JavaScript compiler that turns ES6+ code into runnable ES5 code.

###Why we're using Babel
With Babel, developers can begin using next generation JS code without having to wait for browser compatibility. All ES6 features will soon be included in Google's V8 engine, which supports both node.js and io.js—meaning soon, Babel won't even be necessary anymore.

Essentially, Babel gives us a head start on what will be the new standard in the node and broader JavaScript communities.

###Setting up Babel
You should already have Babel installed after going through the [Set-up](https://github.com/codepath/nodejs_guides/wiki/Setup#install-the-babel-esnext-transpiler) guide. If not, install it:
```
npm install -g babel
```
 
[Set-up](https://github.com/codepath/nodejs_guides/wiki/Setup#install-the-babel-esnext-transpiler) also includes instructions for creating a Babel alias for convenience, which this guide will explain in more detail.

```node
//index.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

let server = app.listen(3000, () => {
  let port = server.address().port;

  console.log(`Example app listening on port ${port}`);
});
```
Once it's installed, you can run ES6 files like `index.js` above from the terminal with `babel-node index.js`.

##`babel` & `babel-node`

Notice that we don't use the `babel` command to execute files. Babel is installed with [two separate CLIs](http://babeljs.io/docs/usage/cli/): `babel` and `babel-node`.

###babel:
**`babel`** compiles files without running them. Running `babel <file>` with no options outputs the file content as stdout:
```
$ babel index.js
'use strict';

var express = require('express');
var app = express();

app.get('/', function (req, res) {
  res.send('Hello World!');
});

var server = app.listen(3000, function () {
  var port = server.address().port;

  console.log('Example app listening on port ' + port);
});
```

#####Compiling to dist directory
You can also compile to a dist directory, with the `--out-dir` option:
```
$ babel index.js --out-dir dist
index.js -> dist/index.js
```
Then with the contents of `dist/index.js` compiled to ES5, we can start the server with `node dist`.

###babel-node:

`babel-node` compiles files *and runs them*. `babel-node <file>` works exactly like `node <file>` after compilation is complete.

```
$ babel-node index.js
Example app listening on port 3000
```

##Options
A number of [options](https://babeljs.io/docs/usage/options/) can be used to enable/disable different features, including:

####`--optional [transformerName...]`
Enable an array of [optional transformers](http://babeljs.io/docs/usage/transformers). Notable transformers include:
 - `es7.asyncFunctions`: enable `async/await` functions available with ES7. 
 - `strict`: automatically write `"use strict"` at the top of all compiled files. (Used in the [Set-up](https://github.com/codepath/nodejs_guides/wiki/Setup#install-the-babel-esnext-transpiler) alias)

####`--stage <value>`
Enable a group of [experimental features](http://babeljs.io/docs/usage/experimental).

The [Set-up](https://github.com/codepath/nodejs_guides/wiki/Setup#install-the-babel-esnext-transpiler) alias uses `--stage 1` to enable ES7 features including `async` functions as a convenient alternative to `--optional` above.

####`only`/`ignore`
Both `--only` and `--ignore` take an array of [glob patterns](http://en.wikipedia.org/wiki/Glob_%28programming%29) to determine which files to compile, but work oppositely. Patterns used with `only` **are compiled**, while those with `ignore` are not. Everything that is not compiled is outputted verbatim, regardless of the option used.

###babelrc
Options can also be enabled using a [babelrc](http://babeljs.io/docs/usage/babelrc/) file in your home directory. Enabling the above options would look like:
```
{
  "stage": 1,
  "optional: ["strict", "es7.classProperties"],
  "ignore": [
    "foo.js",
    "bar/**/*.js"
  ]
}
```

##Resources
 - Test features using [Babel's REPL](https://babeljs.io/repl/)
 - Overview of available [ESNext features](http://babeljs.io/docs/learn-es6/)