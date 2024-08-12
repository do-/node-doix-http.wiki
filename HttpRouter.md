`HttpRouter` is a `doix` [Router](https://github.com/do-/node-doix/wiki/Router) that listens to some [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) port, creates [HttpRequestContext](HttpRequestContext)s and forwards them to registered processors: normally, [WebService](WebService) or [HttpStaticSite](HttpStaticSite) instances.
# Constructor

```js
const {HttpRouter} = require ('doix-http')

const router = new HttpRouter ({
    listen: {port: 8000},
//  server: ...
})

// add message processors here

router.listen ()
```

The only parameter here is the bag of options.

## Options
| Name | Description
| ----------| - 
| `listen` | options for the [`listen()`](https://nodejs.org/docs/latest/api/net.html#serverlistenoptions-callback) method. At least, the `port` should be set.
| `server` | options for the server [construstor](https://nodejs.org/docs/latest/api/net.html#netcreateserveroptions-connectionlistener). May be omitted.
| `logger` | a [winston](https://github.com/winstonjs/winston) logger

## Events
| Name | Description
| ----------| - 
| `start` | emitted at the end of the `listen ()` method. [Tracker.LOGGING_DETAILS](https://github.com/do-/node-events-to-winston/wiki#details-declaration) have the `{listen}` format
| `finish` | emitted at the end of the `close ()` method

# Methods
## `listen ()`
Starts listening to incoming requests. For each of them, creates an [HttpRequestContext](HttpRequestContext) and feeds it to the first matching processor, following the basic [Router](https://github.com/do-/node-doix/wiki/Router) logic.

## `close ()`
This asynchronous method makes the router stop listening to incoming requests.