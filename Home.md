`doix-http` is an addon for [`doix`](https://github.com/do-/node-doix) framework for adding [Web services](https://www.w3.org/TR/ws-arch/) to `doix` [applications](https://github.com/do-/node-doix/wiki/Application).

# Basic usage
In this section, a trivial sample echo service is used to illustrate some of the framework's basic concepts. 

## Prerequisites
### Install
First, as usual:
```
npm install doix-http
```
### Set Up an Application
Then, create a module implementing the necessary business logic. Make a directory, it's path will be referred as `root`. Place there a file `${root}/Echo.js`:
```js
module.exports = {
  getList: function () {
    return this.request
  },
}
```
The method name `getList` here is determined by the default [naming conventions](https://github.com/do-/node-doix/wiki/NamingConventions). Feel free to to alter it as needed.

`this.request` is the part of the `doix` [`Job`](https://github.com/do-/node-doix/wiki/Job) API.
### Start index.js

### Standalone Web Server
```js
const http          = require ('http')
const winston       = require ('winston')
const {Application} = require ('doix')
const {WebService}  = require ('doix-http')

const root = '...', host = '127.0.0.1', port = 8000

const logger = winston.createLogger ({transports: [new winston.transports.Console ()]})
const app    = new Application ({modules: {dir: {root}}, logger})

const ws     = new WebService (app, {name: 'ws', methods: ['GET']})

const srv    = new http.Server ((_, res) => ws.process (res))
srv.listen ({host, port})

// now, check http://127.0.0.1?8000/?type=users
```

### Multiple Virtual Hosts
```js
const http          = require ('http')
const winston       = require ('winston')
const {Application} = require ('doix')
const {WebService}  = require ('doix-http')
const {HttpRouter}  = require ('protocol-agnostic-router')

const root = '...', host = '127.0.0.1', port = 8000

const logger = winston.createLogger ({transports: [new winston.transports.Console ()]})
const app    = new Application ({modules: {dir: {root}}, logger})

const router = new HttpRouter ({name: 'Roo', listen: {host, port}, logger})
router.add (new WebService (app, {name: 'ws', location: '/api', methods: ['GET']}))
// maybe add some more, with different `location`s

router.listen ()

// now, check http://127.0.0.1?8000/api/?type=users
```