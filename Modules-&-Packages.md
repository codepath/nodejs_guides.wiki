##Overview
A **module** is a piece of a program that exports any number of distinct functions, which can be invoked wherever the module is required in the codebase. A **package**, at least in terms of Node.js, is a collection of modules that can be published and installed as a dependency in other programs, most often via [npm](www.npmjs.org).

Here's a bare-bones module called `greet.js`:
```node
module.exports = {
  greet: function(name) {
    console.log('Hello, %s!', name);
  };
};
```
This module exports a function(`greet`) that takes a name as an argument when it is invoked.

**Note**: Some people use the shorthand alias `exports` in place of `module.exports`, but to avoid potentially overwriting `module.exports`  it's best to stick with the full name.

Next, we require the module in a separate file and put it to use:
```node
var greet = require('./greet.js').greet;

greet('Peter');
```
Because I know I only want to use a single method from the `greet` module (if there were more than one being exported), I ended the first line with `.greet`. This assigns my `greet` variable to that particular method instead of the entire object. 

###Require
`require` follows a specific [resolution pattern](https://nodejs.org/api/modules.html) depending on how it is invoked: 

#####Core Modules
If the module name matches any of Node's core modules—`path`, for example—it loads it from its `lib/` directory.
```node
var path = require('path');
```
#####File Modules
If the module name is preceeded by `./` (or other variations), the file is loaded based on that path.
```node
var path = require('./path');
```
So even though `path` is a core module, here `require` would look for a file in the working directory called `path.js`, `path.json`, or `path.node`, in that order, and load whatever is exported from there.

**Note**: Of course this usage would force the core `path` module to be referenced by a different name, which is not good practice, so this is purely for example purposes.

#####Installed Modules
Finally, if the module name doesn't match a core module and isn't preceeded by `./`, Node checks if it is installed in the `node_modules` directory.

###node_modules
When developing a project using Node, you'll likely want to take advantage of the myriad third-party modules available in the [npm registry](http://npmjs.org). Installing one individually from the command line looks like:
```
npm install fs-extra
```
This defaults to the latest version of [fs-extra](http://npmjs.org/package/fs-extra), but if I knew I wanted a specific version I could've written:
```
npm install fs-extra@<version>
```
Each dependency that is added to a project is downloaded and saved in a `node_modules` directory created once `npm install` is initally executed. `npm install` not only installs the specified package to the root `node_modules`, but also includes all of that package's dependencies in its own `node_modules`, and so on.

####A note on global vs. local packages
npm provides the option to install packages in a global directory with the `-g` flag, which can cause some people to wonder where to install a given package. On the one hand, if the package in question has command line functionality that can be used independently of a given project, such as [mocha](http://npmjs.org/package/mocha) or [express](http://npmjs.org/package/express), install it globally. On the other hand, if a module is required in your project, it needs to be installed locally (as above), even if it's already installed globally. [More information](http://blog.nodejs.org/2011/03/23/npm-1-0-global-vs-local-installation).

###package.json
Running `npm init` inside a project directory creates the `package.json` file with some default metadata (if you hit return at each prompt):
```
{
  "name": "modules-and-packages",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```
`name` and `version` are the most important properties here, because they are what is stored by npm when the module is published.

**Note**: Although `1.0.0` is the default version, it really should be updated to `0.0.1` to adhere to semver guidelines, as explained below.

`description`, `author`, and `license` are self-explanatory, but `main` and `scripts` are worth some explanation.

#####main
This is the name of the file that is initally read when a module is `require`d by another—its entry point. So when I `require('fs-extra')`, Node finds the corresponding directory in `node_modules`, reads its `package.json` to find that `main` is `./lib/index`. The `main` property can be removed entirely if `index.js` exists at the root level of the module and is the desired entry point.

#####scripts
The `scripts` object is for specifying any convenience commands to be used at the command line. As it is in the example, if we run `npm test`, it would echo the message above. If we know we're going to use a certain package for testing, like mocha, we can change the value of `test` to `mocha`.

`test` is one of two special script commands, the other being `start`. If we updated `scripts` to look like this:
```
"scripts": {
  "test": "mocha",
  "start": "node index.js"
}
```
Now we can run `npm start` to execute whatever is inside `index.js`, instead of typing `node index.js` ourselves.

Any number of other scripts can be added, but it's important to note anything besides `test` and `start` must be executed with `npm run <script>`.

####package.json dependencies
The above syntax for installing `fs-extra` adds it to `node_modules` and allows us to use it in our code, but in order for the project to be effectively shared with others, we need to `--save` it in `package.json`:
```
npm install --save fs-extra
```
Now `package.json` includes:
```
"dependencies": {
  "fs-extra": "^0.18.2"
}
```
If we want to include a module we know will only be used in a development environment we can run:
```
npm install --save-dev mocha
```
And `package.json` distinguishes it like so:
```
"devDependencies": {
  "mocha": "^2.2.4"
}
```
Having this data saved in `package.json` is how `npm install` is able to install all of the correct dependencies for each package.

Conversely, if it turns out we don't need a certain module and want to remove it from `package.json` and `node_modules`, run:
```
npm uninstall --save fs-extra
```
####Semver in package.json
Notice that the `package.json` dependencies include a three-number hierarchical version number, following the [semver](http://semver.org/) guidelines. `package.json` allows for a number of specifications when it comes to which versions to include, with increasing paranoia:

#####Asterisk (`*`)
Replacing the version number with `"*"` (or `"latest"`) tells npm to install whatever the latest version is, regardless of potential incompatibility. 

#####Caret (`^`)
The examples shown include a preceeding caret, which is added by default when modules are installed individually. This allows the given module to be updated to any new version with a matching MAJOR value. For example, `fs-extra` can be freely updated until the latest version becomes `1.0`, which denotes breaking changes.

#####Tilde (`~`)
The tilde is similar to the caret, but only allows updates at the PATCH level. If the version number for `mocha` were written as `~2.2.4`, any version beginning with `2.3` would be ignored.

#####Nothing
Saving a version number with no other characters locks the module at that specific version so no updates are included, even at the patch level. This occurs when installing with the `<name>@<version>` syntax above.


For more information on `package.json`, see [here](https://docs.npmjs.com/files/package.json).