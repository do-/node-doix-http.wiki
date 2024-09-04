`WebService` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs for each HTTP request came from an [HttpRouter](https://github.com/do-/node-protocol-agnostic-router/wiki/HttpRouter).

Each job produced have the original [HttpRequestContext](https://github.com/do-/node-protocol-agnostic-router/wiki/HttpRequestContext) injected as the `http` field, so business methods see it as `this.http` and can, for instance call, `this.http.response.setHeader (..., ...)` directly, though it's recommended to avoid such practice and to use, instead of that, the high level API described here.

When some HTTP specific is absolutely necessary, application developers are encouraged to format non-standard responses with the [`http-errors`](https://www.npmjs.com/package/http-errors) library or, at least, to follow its naming conventions (the `statusCode` property etc.)

`WebService` is presumed to be configurable enough to be used as is in most applications, but it may be better to subclass it in some cases. Still, in such conditions it always worth to first consider subclassing `HttpParamReader` and/or `HttpResultWriter`, leaving `WebService` intact.

```js
const svc1 = new WebService (app, {

        name: 'myEndPoint',
        location: '/my-end-point/',
// OR	test: http => http.path [0] === 'my-end-point',

	methods: ['POST'],
	
//      request     : {},
//      getRequest  : ctx => {...ctx.pathParams, ...ctx.searchParams, ...ctx.bodyParams},
//      parse       : str => JSON.parse (str),        // for .bodyParams
//      stringify   : obj => JSON.stringify (obj),    // for .write ({...})
//      createError : err => createError (500, err, {expose: false}),

//      maxBodySize : 10 * 1024 * 1024
//      pathMapping :       // e. g. ([type, id]) => ({type, id})
//      keepBody    :       // e. g. function () {return this.path [0] === 'huge'}

//      statusCode  : 200
//      charset     : 'utf-8'
//      contentType :       // e. g. 'text/xml', 'application/soap+xml'

//	globals:    {},
//	generators: {},
//      pools:      {},
//	on:         {},

//      logger:     app.logger,

//      maxLatency: Infinity, 
//      maxPending: Infinity, 

})
```
# Constructor
In the example above, lines commented out represent default values, uncommented ones show mandatory options.

## Options
| Name | Description
| ---- | -- |
| `on` | a bag of event handlers (inherited)
| `location` | common prefix to URLs of all requests processed, like Apache httpd's [<Location> directive](https://httpd.apache.org/docs/current/mod/core.html#location). Cannot be set with `filter`.
| `filter` | an `HttpRequestContext => Boolean` general function detecting whether this JobSource must process the incoming message (normally, `location` should be set)
| `methods` | Array of [HTTP method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) names. Requests with methods not in list are rejected with the [405 Method Not Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405) error
| `getRequest` | The method to calculate `job.request` based on incoming [`HttpRequestContext`](https://github.com/do-/node-http-server-tools/wiki#reading-incoming-data)


# Methods
## `[Router.PROCESS_MESSAGE] (http)`
As in any `JobSource`, creates a new `Job` instance based on current context (here, `HttpRequestContext`), sets its event handlers and launches the execution. For `WebService`, those handlers include parsing http request and writing http response (for details, see above).

## `returnError (job)`
Uses the `dumper` to return an HTTP response based on `job.error`.

## `returnResponse (job)`
Uses the `writer` to return an HTTP response based on `job.result`.

## `validate (job)`
Verifies the `job` prior to even trying to fetch any logical parameters. In the default implementation, only calls `validateMethod (job)`.

## `validateMethod (job)`
Checks for `job.http.request.method` to be in the `methods` list, otherwise schedules throwing an error with `{statusCode: 405}` by the end of handling the `start` event. 
