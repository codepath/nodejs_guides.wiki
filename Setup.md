## Overview

This document is a quick guide to preparing for node.js Development.

## Documentation

See the [node.js API](https://nodejs.org/api/all.html) and [npm](https://docs.npmjs.com) documentation.

## Download Node.js

Officially, it's pronounced "node dot js", but you may get some skew glances when saying that in real life.

### Which Version?

Typically you'll use the latest [node.js stable branch](https://nodejs.org/download/) because it comes with the newest version of V8.

**A Note on Semver:**

[Semver](http://semver.org) versioning uses a 3 number hierarchy, major.minor.patch (e.g., 2.1.4), where majors are backwards breaking, minors signify new functionality, and patches are for bug fixes. Occasionally, new major versions require lead time before 3rd-party packages are updated. In those instances, you'll be better off with the latest release of the previous major version. (e.g., If 4.0.0 were just released, you would be better off with the latest 3.\*.\* to avoid dependency compatibility issues)

**Pre 1.0**

0.\*.\* releases of node.js follows an even/odd versioning scheme; Odd minor numbers (e.g., 0.9, 0.11) are used for unstable branch development, while even minor numbers (e.g., 0.10, 0.12) are used for stable branch development. Stable branch patch versions are backwards compatible, while unstable patch versions are often breaking. Stable branch versions are always recommended for production use.

### Recommended Installation Path: `nvm`

[NVM](https://github.com/creationix/nvm) supports nearly every version of node.js and enables both quick transitions between versions and switching on a session basis.

```bash
# Install nvm
curl https://raw.githubusercontent.com/creationix/nvm/v0.24.1/install.sh | bash
nvm install stable          # Install latest stable version
nvm alias default stable    # Set as version to load by default in the future
```

Alternatively, on OSX install `nvm` through homebrew[[1](http://blog.modulus.io/install-nodejs-and-iojs-together-safely), [2](http://nothingtodisplay.org/setting-up-nvm-node-npm-on-os-x-mavericks/)].

### Alternative Installation Paths:

[Download from nodejs.org's node.js stable branch](https://nodejs.org/download/)

## Turn on ESNext features

"ESNext" is an umbrella term used to refer to the slate of new features that are rapidly being added to the JavaScript language. Currently, many are supported by V8, though some are behind a V8 runtime flag.

Create an alias for node with the desired V8 flags:

```bash
nodealias="alias node='node --harmony --use-strict --harmony_destructuring --harmony_default_parameters '"
echo $nodealias >> ~/.bash_profile                 # Persist alias
source ~/.bash_profile                             # Load in current shell
```

## Verify npm Install

*Note:* Throughout this setup we'll be using `-g` to install packages. For an explanation, see [global vs installed packages](http://blog.nodejs.org/2011/03/23/npm-1-0-global-vs-local-installation). (*Summary:* `-g` packages are executable in the terminal, local packages can be loaded programmatically with `require()`)

```bash
# npm is updated more frequently than node
# So, let's install the latest npm
npm install -g npm@latest    

# If that fails for permission reasons, you have 2 options:
# Option 1: chown the install directory e.g. /usr/local
sudo chown -R $(whoami) `npm config get prefix`

# Option 2, Step 1: Set the npm install path to a custom directory
mkdir ~/.npmprefix && npm config set prefix ~/.npmprefix

# Option 2, Step 2a: Persist the custom npm install directory
npmpath='export PATH=`npm config get prefix`/bin:$PATH'

# Option 2, Step 2b: Add to your executable path
# OSX
echo $npmpath >> ~/.bash_profile && source ~/.bash_profile
# Linux
echo $npmpath >> ~/.bashrc && source ~/.bashrc
```
See the [npm documentation on fixing permissions](https://docs.npmjs.com/getting-started/fixing-npm-permissions) for a more comprehensive explanation of the above.

## Install ESLint

To avoid common mistakes, we'll use [eslint](http://eslint.org/docs/rules/) to lint our code throughout development.

```bash
npm install -g eslint@1.x babel-eslint
```

Typically, we won't run eslint directly. Instead, we will will depend on IDE or text editor integration. 

For ESLint configuration, we'll expect an `.eslintrc` file to exist at the root of our project (`SublimeLinter-contrib-eslint` will also pick it up from `~/.eslintrc`). We recommended the following [.eslintrc](https://github.com/codepath/nodejs_guides/blob/master/.eslintrc): 

```json
{
  "env": {
    "node": true,
    "es6": true
  },
  "parser": "babel-eslint",
  "rules": {
    "curly": [2, "multi-line"],
    "no-throw-literal": 1,
    "strict": "never",
    "semi": [2, "never"],
    "quotes": "single",
    "no-var": 1,
    "eol-last": 1,
    "no-new-require": 1,
    "no-sync": 1,
    "no-mixed-requires": [1, false],
    "comma-dangle": 0,
    "new-cap": [2, {
      "capIsNewExceptions": ["Schema"]
    }]
  }
}
```

## Install the nodemon daemon

We'll frequently use  `nodemon` to create a server daemon to watch our project files and auto-restart on changes and crashes.

1. Install nodemon:

  ```bash
  npm install -g nodemon
  ```
2. Use nodemon to start your server:

  ```bash
  nodemon -- index.js --foo=bar
  ```

  *Note:* The `--` is to separate `nodemon` arguments from `node` arguments for our application.

## Install an Editor

### Recommended: JetBrains IntelliJ or WebStorm (IDEs)

* [JetBrains WebStorm](https://www.jetbrains.com/webstorm/) ($50 after trial) ([Features](https://www.jetbrains.com/webstorm/features/#nodejs), [Configuration](https://www.jetbrains.com/idea/help/running-and-debugging-node-js.html))
* [JetBrains IntelliJ](https://www.jetbrains.com/idea) ($199 after trial) ([Features](https://www.jetbrains.com/idea/features/nodejs.html), [Configuration](https://www.jetbrains.com/idea/help/running-and-debugging-node-js.html))

    Follow the [Setup Guide](http://guides.codepath.com/nodejs/Editors:-WebStorm-&--IntelliJ) to add node.js code completion and in-editor running and step-debugging. JetBrains also has excellent documentation. Google is your friend: [WebStorm](https://www.google.com/search?q=webstorm+node.js), [IntelliJ](https://www.google.com/search?q=intellij+node.js)

To use `nvm`, `bode` and `bodemon` with IDEs, you'll need to create executables instead of aliases:

```bash
# Create a consistent location for node, npm, bode and bodemon
mkdir ~/bin
echo 'exec node "$@"' > ~/bin/node
echo 'exec npm "$@"' > ~/bin/npm
echo 'exec bode "$@"' > ~/bin/bode                # If you're using Babel
echo 'exec bodemon "$@"' > ~/bin/bodemon          # If you're using Babel
chmod -R +x ~/bin/
```

### Free-ish Alternative: Sublime Text (Text Editor)

Sublime Text setup steps:

1. Download [Sublime Text 3](http://www.sublimetext.com/3)
2. Install [Sublime Package Control](https://packagecontrol.io/installation)
3. Install the following Sublime packages:
    - [SublimeLinter](https://github.com/SublimeLinter/SublimeLinter3)
    - [SublimeLinter-contrib-eslint](https://github.com/roadhump/SublimeLinter-eslint)
    - [Sublime Babel](https://github.com/babel/babel-sublime)    

    *Note: For instruction on how to install packages, see the Sublime Package Control [Basic Functionality Documentation](https://packagecontrol.io/docs/usage)*
5. Instal the global npm [babel-eslint](https://github.com/babel/babel-eslint) package

    ```bash
    # You likely have some of these installed already
    npm install -g eslint babel babel-eslint
    ```

### Honorable metions

* [Visual Studios Code](https://code.visualstudio.com) (IDE, Free)
* [Nodeclipse](http://www.nodeclipse.org) (IDE, Free)
* [Atom](https://atom.io) (Text Editor, Free) - Github's Hackable Editor

## Windows

There are some windows specific issues you may encounter. The following additional Windows-only setup steps will help you avoid them.

### ANSI escape codes

`cmd.exe`'s lack of support for ANSI escape codes (text coloring in the terminal). Since `babel-node` uses these by default, and does not have an easy way to turn them off, we'll need to add ANSI support to make our `babel-node` errors readable:

![ANSI Encoding Errors](http://i.imgur.com/CU8wtR6.png)

0. Install [`ansicon`](https://github.com/adoxa/ansicon#installation)  
0. Place `ansicon/x86/` or `ansicon/x64/` on your `PATH`
0. Start a `cmd.exe` by running the `ansicon` exe that you added to your path in the previous step.
0. If you are using `git-bash`, you will need to start your `git-bash` session from your `ansicon` terminal by executing `git-bash-directory/sh.exe --login -i`.

## *Optional* Advanced Setup

### Install the Babel ESNext Transpiler

The new JavaScript language features in [ESNext](https://babeljs.io/docs/learn-es6/) will eventually make it into V8, on which node.js runs. Rather than wait for V8 to support ESNext, we can use [Babel](https://babeljs.io/docs/using-babel/) to [transpile](http://en.wikipedia.org/wiki/Source-to-source_compiler) ESNext code into a JavaScript version currently supported by node.js.

1. Install `babel` and create the `:

    ```bash
    npm install -g babel babel-cli                     # Install Babel
    bodealias="alias bode='babel-node -- '"            # Alias babel-node to bode
    echo $bodealias >> ~/.bash_profile                 # Persist alias
    source ~/.bash_profile                             # Load in current shell
    bode                                               # Use ESNext today
    >
    ```

1. Create the `bodemon` alias (`babel` + `nodemon`):

  ```
  bodemonalias="alias bodemon='nodemon --exec babel-node -- -- '"
  echo $bodemonalias >> ~/.bash_profile                # Persist alias
  bodemon somefile.js
  ```
  
**Note:** Get familiar with the `bode` and `bodemon` aliases and use them in place of `node` and `nodemon` throughout the course.
