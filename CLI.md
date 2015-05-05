A command-line-interface (CLI) is an interface to a process that uses arguments passed on the command line and occasionally stdin as input, and stdout and stderr as output. The most common examples would be `ls` in bash and `dir` in windows.

## Arguments

In node, arguments passed to the process are accessible at [process.argv](https://nodejs.org/docs/latest/api/process.html#process_process_argv_):

```node
// print process.argv
process.argv.forEach((val, index) => {
  console.log(index + ': ' + val);
})
```

```bash
$ node index.js one two=three four
0: node
1: /Users/crabdude/node_project/index.js
2: one
3: two=three
4: four
```

From the above, you can see `process.argv` is a mere array of string values with no parsing. However, for most CLIs, there is a common convention:

1. Use `-` for argument flags of one character
1. Use `--` for argument flags of more than 1 character
1. Use `=` following a flag to pass a value (e.g., `-f=123` or `--flag=123`).
1. Separate multi-character flags or flags with values with a space (e.g., `-abc ---flag1=123 --flag2=123 -d=456`
1. Arguments without `-` or `--` are treated as commands
1. `-h` displays documentation

So we will typically use a package like [yargs](https://www.npmjs.com/package/yargs) to provide better argv parsing support:

```node
#!/usr/bin/env node
var argv = require('yargs').argv;
console.log(`(${argv.x}, ${argv.y})`)
console.log(Boolean(argv.z))
```

```bash
$ ./index.js -x 10 -y=21 -z
(10,21)
true
```

## Stdin & Stdout

`process.stdin` and `process.stdout` are readable and writable [streams](http://guides.codepath.com/nodejs/Streams) respectively. Typically, we'll use `process.stdout` to output the contents of a readable stream like an http request instead of having to `console.log` every packet as it comes in:

```node
// Use
req.pipe(process.stdout)

// Instead of
req.read(data => console.log(String(data)))
```

Likewise, we'll typically pipe `process.stdin` to a destination stream:

```node
process.stdin.pipe(fs.createWriteStream(argv.log))
```

## Commander
[Commander](https://github.com/tj/commander.js) is a full-featured and popular node module used for easy parsing of command line arguments. Features include auto generated help, command line prompts, and command parsing. 

Commander also supports [variadic arguments] on the last argument (https://www.npmjs.com/package/commander#variadic-arguments). This feature allows a variable set of arguments to be passed into a command. [Commander API Documentation](http://tj.github.io/commander.js/)

Using commander, arguments passed to the process are accessible using `.args`

```node
#!/usr/bin/env node
var program = require('commander')
program.parse(process.argv)

console.log('arguments: ' + program.args)
```

```bash
$ ./index.js one two three
arguments: one,two,three
```

Options with commander are defined using `.option()` method. This also serves as documentation for the options.

```node
#!/usr/bin/env node
var program = require('commander')
program
  .options('-c, --color [color]', 'Specify color')
  .parse(process.argv)

console.log('Color choice: ' + program.color)
```

```bash
$ ./index.js -c blue
Color choice: blue
```

```bash
$ ./index.js -h

Usage: index [options]

Options:

-h, --help  output usage information
-c, --color Specify color
```

Commander offers variadic arguments on commands. A variadic argument is specified using `...` Only the last argument can be variadic.

```node
#!/usr/bin/env node
let program = require('commander')

program
  .command('add [toppings...]')
  .action(function (toppings) {
    console.log('Pizza toppings: ' + toppings)
  })
program.parse(process.argv)
```

```bash
$ ./index.js add cheese
Pizza toppings: cheese
$ ./index.js add cheese peppers
Pizza toppings: cheese,peppers
```