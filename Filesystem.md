##Overview

Node provides a core [file system module](https://nodejs.org/api/fs.html) (`fs`) for performing any CRUD operations on local system files. 

All of the `fs` methods require at least one file or directory path, as well as a callback. Relative paths are acceptable if the file exists in the current directory, otherwise it must be absolute.

*Note*: Each method also has a sync version, which should **only be used on the first event loop tick**, to avoid blocking the entire process.

##Examples

Note: The node.js core APIs, by default, use callbacks. These guides will assume you are using [`songbird`](http://npmjs.com/package/songbird) to expose the `promise = module.promise.method(...)` helper API (e.g., `promise = fs.promise.readdir(...)`).
```
npm install --save songbird
```

First, require the module at the top of the file, as well as `songbird`:
```node
let fs = require('fs')
require('songbird')
```

Here are some basic examples of different operations:

###Creating a file
```node
let msg = 'Hello, World!'

fs.promise.writeFile('helloworld.txt', msg).then(console.log('File created'))
```
**Using stream**:
```node
let msg = 'Hello, World!'

let stream = fs.createWriteStream('helloworld.txt')
stream.write(msg);
stream.end();
```

###Reading a file
```node
fs.promise.readFile('helloworld.txt', 'utf8').then(console.log)
```
Here we set the encoding to `utf8` so the file content returns as a string.

**Using stream**:
```node
let stream = fs.createReadStream('helloworld.txt')
stream.on('data', 'utf8', (data) => {
  console.log(data);
})
stream.on('end', () => {
  stream.close();
})
```

###Updating a file

Updating files is easy because the above methods for creating files automatically overwrite any content if executed with an existing file path. Some other methods for updating files include:

#####`fs.appendFile`
```node
let msgToAppend = '\nHow are you?'

fs.promise.appendFile('helloworld.txt', msgToAppend)
  .then(console.log('File appended'))
  .catch(console.log);
```
`appendFile` is very similar to `writeFile`, but the content is added to the end of the file without overwriting anything.

#####`fs.rename`
```node
let oldPath = 'helloworld.txt'
let newPath = 'heyworld.txt'

fs.promise.rename(oldPath, newPath)
  .then(console.log(`${oldPath} renamed ${newPath}`))
  .catch(console.log);
```

####Deleting a file
```node
fs.promise.unlink('helloworld.txt')
  .then(console.log('File deleted')
  .catch(console.log)
```
#####`rimraf`
[`rimraf`](http://npmjs.org/package/rimraf) is a useful package that allows non-empty directories to be deleted, while `fs.unlink` does not. **It also allows recursive deletion, so be careful not to accidentally erase the file you're working on.**
```
npm install --save rimraf
```
Once it's installed:
```
let rimraf = require('rimraf');

rimraf.promise('path/to/directory')
      .then(console.log('Directory deleted'))
      .catch(console.log);
```

##`fs.stat`
`fs.stat` returns a [`stats` object](https://nodejs.org/api/fs.html#fs_class_fs_stats) filled with data about whichever path was passed as an argument, including its size and the dates it was last accessed and modified. `Stats` also includes a number of helper methods for determining the given path's function in the file system, such as `isFile` and `isDirectory`: 
```node
async ()=> {
  let stat = await fs.promise.stat('foo/bar')
  if (stat.isDirectory()) {
    // do work
  }
}()
```

##`fs.watch` & chokidar
`fs.watch` (and `fs.watchFile`) tracks any changes made in a given file or directory, and returns a `rename` or `change` event.
```node
fs.watch('path/to/file/or/dir', (event, filename) => {
  if (event === 'rename') {
    console.log('File was renamed or deleted');
  } else if (event === 'change') {
    console.log('File was changed');
  }
})
```
However, `fs.watch` is well known to be [unreliable](https://nodejs.org/api/fs.html#fs_caveats) across different platforms. For example, the `filename` callback parameter is actually not reported on OSX. Furthermore, often simple changes are reported as `rename` events.

####chokidar
[`chokidar`](https://www.npmjs.com/package/chokidar) is a package that wraps `fs.watch` and `fs.watchFile` and effectively resolves their unreliability. 
```node
let chokidar = require('chokidar');

let watcher = chokidar.watch('.', {ignored: 'node_modules'})

watcher.on('all', (event, path, stat) => {
  console.log(event, path);
  if (event === 'change') {
    console.log(stat);
  }
});
```
This example assigns a watcher to the entire current directory (`'.'`), to register all events, ignoring `node_modules/`.

`add`, `addDir`, `change` events each return the same `stats` object as `fs.stat` above.

Additional files can easily be added to the watcher (in cases when not all files are already being watched) with:
```node
watcher.add('addition.txt')
```
And removed:
```node
watcher.unwatch('someFile.js');
```

##fs-extra
[`fs-extra`](http://npmjs.org/package/fs-extra) is a third-party package that wraps `fs` and provides a few more helpful methods. Once it's `npm install`ed, requiring the core `fs` module is unnecessary.
```node
let fs = require('fs-extra')
```