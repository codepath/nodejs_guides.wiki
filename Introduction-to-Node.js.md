# Overview

"Node.js" is several things:

- A set of [IO-bindings](https://nodejs.org/docs/latest/api/all.html) for the V8 JavaScript VM
- A package and module system (`require()`, `node_modules`)
- An [ecosystem](https://www.npmjs.com) of packages and modules (`npm`)
- A software writing [philosophy](http://blog.izs.me/post/48281998870/unix-philosophy-and-node-js)

**"Core is small. Userland is large."**

Keep this in mind while writing code in the node.js ecosystem. The small number of core modules and the multiplicity of 3rd-party packages is node.js' solution to the standard library problem: ["The standard library is where modules go to die."](http://www.leancrew.com/all-this/2012/04/where-modules-go-to-die/)

In languages with a standard library, frequently the core modules become bloated, stagnated and are crippled by being coupled to the language version and the sheer amount of code that depends on them. The node.js project takes a different approach by focusing on only providing IO-bindings and a very small handful of utility libraries to increase operability (e.g., `Stream`, `EventEmitter`, `util`).

## What Makes Node.js Different?

There are 3 defining characteristics that make node.js unique:

1. Asynchronous (non-blocking) IO (single-threaded event-loop runtime)
1. JavaScript: Simplicity, pervasiveness, reusable on front-end
1. Ecosystem: The web & JavaScript are not owned by anyone resulting in an explosion of innovation

Typically though, it's the asynchronous (non-blocking) IO that is the focus when discussing node.js. This makes node.js an **excellent** choice for [IO-bound](http://en.wikipedia.org/wiki/I/O_bound) tasks, but a poor choice for [CPU-bound](http://en.wikipedia.org/wiki/CPU-bound) tasks.

# Asynchronous (Non-blocking) IO

When we say non-blocking IO, we mean that execution of the program does not wait for an IO operation (e.g., filesystem read/write, database call, network request, ...) to complete before proceeding:

```node
// Bad (blocking)
let data = fs.readFileSync(filePath)
console.log(data)                       // Execute BEFORE somethingUnrelated()
somethingUnrelated()

// Good (non-blocking)
fs.promise.readFile(filePath)
    .then(console.log)                  // Execute AFTER somethingUnrelated()
somethingUnrelated()
```

The primary benefit and virtue of non-blocking IO and an event-loop based runtime is cooperative multi-tasking (allowing for reduced latency for [IO-bound](http://en.wikipedia.org/wiki/I/O_bound) tasks) and a much lower memory footprint due to the elimination of [thread overhead](http://stackoverflow.com/questions/10773564/which-would-be-better-for-concurrent-tasks-on-node-js-fibers-web-workers-or-t).

# Hello World

First, [setup your environment](http://guides.codepath.com/nodejs/Setup). 

Second, you have 3 options for writing your node.js Hello World:

### REPL

```bash
$ node
> console.log('hello world!')
hello world
undefined
```

*Note:* `undefined` is the return value of the previous statement.

### `-e`

```bash
$ node -e "console.log('hello world!')"
hello world
```

### File

```node
// index.js
console.log('hello world!')
```

```bash
$ node index.js
hello world
```

# `npm`

The [Node Package Manager](https://docs.npmjs.com) (`npm`), comes with node.js. `npm` provides the following functionality:

- Install/publish 3rd-party packages & dependencies

    ```bash
    npm install lodash --save # --save adds the dependency to the package.json 
    ```
- Utility operations for running applications (e.g., `npm init`, `npm start`, `npm test` & `npm shrinkwrap`)

To learn more, see the [Modules & Packages Guide](http://guides.codepath.com/nodejs/Modules-&-Packages) as well as the **highly recommended** self-paced [`how-to-npm`](http://nodeschool.io/#how-to-npm) Nodeschool.io Workshopper.



# Next Steps

## That's it.

Without covering the specifics of the various core modules or rehashing topics like [Filesystem](http://guides.codepath.com/nodejs/Filesystem), [Control-flow](http://guides.codepath.com/nodejs/Control-flow), [Modules & Packages](http://guides.codepath.com/nodejs/Modules-&-Packages), [Networking](http://guides.codepath.com/nodejs/Networking) or [JavaScript](http://guides.codepath.com/nodejs/Basic-JavaScript) covered already in other guides, there's not much else to cover.

## Nodeschool.io

[Nodeschool.io](http://nodeschool.io) is a set of self-paced community built and maintained workshops ("Workshoppers") for learning and building solutions to various common core concepts. It is **highly recommended** that you run through the following workshoppers:

### Core
- [`javascripting`](http://nodeschool.io/#javascripting) - JavaScript
- [`learnyounode`](http://nodeschool.io/#learnyounode) - node.js fundamentals
- [`how-to-npm`](http://nodeschool.io/#how-to-npm) - `npm` features
- [`stream-adventure`](http://nodeschool.io/#streamadventure) - `Streams` (Excellent)

### Recommended Electives
- [`functional-javascript-workshop`](http://nodeschool.io/#functionaljavascript) - Functional programming is crucial to writing good code in node.js
- [`promise-it-wont-hurt`](http://nodeschool.io/#promise-it-wont-hurt) - The ES6 `Promise` API
- [`count-to-6`](http://nodeschool.io/#count-to-6) - Other useful ES6 language features
- [`planetproto `](http://nodeschool.io/#planetproto) - Prototypal Inheritance
- [`learn-generators`](http://nodeschool.io/#learn-generators) - Async generators are an ES6 hack for writing ES7 `async` functions (will teach `async/await` but with `function*/yield` instead)

### HTTP Frameworks
Consider completing at least one of the following:

- [`expressworks `](http://nodeschool.io/#expressworks)
- [`makemehapi `](http://nodeschool.io/#makemehapi)
- [`kick-off-koa `](http://nodeschool.io/#kick-off-koa)