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
That will be our application: the `Users` module implementing the sole `getList` method.
## Standalone Web Server
```
const http          = require ('http')
const winston       = require ('winston')
const {Application} = require ('doix')
const {WebService}  = require ('doix-http')

const root = '...', host = '127.0.0.1', port = 8000

const logger = winston.createLogger ({transports: [new winston.transports.Console ()]})
const app    = new Application ({modules: {dir: {root}}, logger})
const ws     = new WebService (app, {name: 'ws', methods: ['GET']})
const srv    = new http.Server ((_, res) => ws.process (res)).listen ({host, port})
```