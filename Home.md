# How to use
## Prerequisites
Make a directory, it's path will be referred as `root`. Place a file `${root}/Users.js`:
```js
module.exports = {
  getList: function () {
    return [{id: 1, label: 'Admin'}]
  },
}
```
That will be our application code base: the `Users` module implementing the sole `getList` method.
## Standalone Web Server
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

## Multiple Virtual Hosts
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