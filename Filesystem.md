##Overview

Node provides a core [file system module](https://nodejs.org/api/fs.html) (`fs`) for performing any CRUD operations on local system files. 

All of the `fs` methods require at least one file or directory path, as well as a callback. Relative paths are acceptable if the file exists in the current directory, otherwise it must be absolute.

*Note*: Each method also has a sync version, which should **only be used on the first event loop tick**, to avoid blocking the entire process.

##Examples

First, require the module at the top of the file:
```node
let fs = require('fs')
```
####Songbird
[Songbird](https://www.npmjs.com/package/songbird) allows all of Node's async functions to be handled with promises rather than callbacks, including exception handling.
```
npm install --save songbird
```
Then in the file:
```node
require('songbird')
```
Here are some basic examples of different operations with and without Songbird:

###Creating a file
```node
let msg = 'Hello, World!'

fs.writeFile('helloworld.txt', msg, (err) => {
  if (err) throw err;
  console.log('File created')
});
```
**Songbird**:
```node
let msg = 'Hello, World!'

fs.promise.writeFile('helloworld.txt', msg).then(console.log('file created'))
```
**Stream**:
```node
let msg = 'Hello, World!'

let stream = fs.createWriteStream('helloworld.txt')
stream.write(msg);
stream.end();
```

###Reading a file
```node
fs.readFile('helloworld.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});
```
Here, we set the encoding to `utf8` so `data` returns as a string.

**Songbird**:
```node
fs.promise.readFile('helloworld.txt', 'utf8').then(console.log)
```
**Stream**:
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

fs.appendFile('helloworld.txt', msgToAppend, (err) => {
  if (err) throw err;
  console.log('File appended')
});
```
`appendFile` is very similar to `writeFile`, but the content is added to the end of the file without overwriting anything.

**Songbird**:
```node
let msgToAppend = '\nHow are you?'

fs.promise.appendFile('helloworld.txt', msgToAppend).then(console.log('File appended'));
```
#####`fs.rename`
```node
let oldPath = 'helloworld.txt'
let newPath = 'heyworld.txt'

fs.rename(oldPath, newPath, (err) => {
  if (err) throw err;
  console.log(`${oldPath} renamed ${newPath}`);
});
```
**Songbird**:
```node
let oldPath = 'helloworld.txt'
let newPath = 'heyworld.txt'

fs.promise.rename(oldPath, newPath).then(console.log(`${oldPath} renamed ${newPath}`));
```

####Deleting a file
```node
fs.unlink('helloworld.txt', (err) => {
  if (err) throw err;
  console.log('File deleted')
});
```
**Songbird**:
```node
fs.promise.unlink('helloworld.txt').then(console.log('File deleted');
```
#####`rimraf`
[`rimraf`](http://npmjs.org/package/rimraf) is a useful package that allows non-empty directories to be deleted, while `fs.unlink` does not. **It also allows recursive deletion, so be careful not to accidentally erase the file you're working on.**
```
npm install --save rimraf
```
Once it's installed:
```
let rimraf = require('rimraf');

rimraf('path/to/directory', (err) => {
  if (err) throw err;
});
```

##fs-extra
[`fs-extra`](http://npmjs.org/package/fs-extra) is a third-party package that wraps the core `fs` module and provides a few more helpful methods. Once it's installed, the core `fs` isn't needed.
```node
let fs = require('fs-extra')
```

##fs.stat
Todo...

##fs.watch & chokidar
Todo...
