## Overview

This document is a quick guide to preparing for iOS Development.

## Download Node.js or IO.js

Officially, it's pronounced "node dot js", but you may get some skew glances if you say that in real life.

### Recommended:

[NVM](https://github.com/creationix/nvm) supports nearly every version of node.js and io.js, and enables both quick transitions between versions and switching on a session basis.

```
nvm install iojs          #Install latest io.js
nvm alias default iojs    # Set io.js to load on every session
```

Or download them directly:
[Latest node.js](https://nodejs.org)
[Latest io.js](https://iojs.org/en/index.html)

## Install the Babel Transpolar

```
npm install -g babeljs