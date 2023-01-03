`HttpJobSource` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs for each HTTP request caming from an [HttpRouter](HttpRouter).

Each job produced have the original [HttpRequestContext](HttpRequestContext) injected as the `http` field, so business methods see it as `this.http` and can, for instance call, `this.http.response.setHeader (..., ...)` directly, though it's recommended to avoid such practice and to use, instead of that, the high level API described here.

When some HTTP specific is absolutely necessary, application developers are encouraged to format non-standard responses with the [`http-errors`](https://www.npmjs.com/package/http-errors) library or, at least, to follow its naming conventions (the `statusCode` property etc.)

`HttpJobSource` is presumed to be configurable enough to be used as is in most applications, but it may be better to subclass it in some cases. Still, in such conditions it always worth to first consider subclassing `HttpParamReader` and/or `HttpResultWriter`, leaving `HttpJobSource` intact.

```js
const svc1 = new HttpJobSource (app, {

        location: '/_back/',
// OR	test: ({request: {url}}) => url.indexOf ('/_back/?') === 0,

	methods: ['POST'],
	
	reader: new HttpParamReader ({
		from: {
			searchParams: true,
			bodyString: s => JSON.parse (s),
		}
	}),
	
	writer: new HttpResultWriter ({
		type: 'application/json',
		stringify: content => JSON.stringify ({
			success: true, 
			content: content, 
                })
	}),

	dumper: new HttpResultWriter ({
		code:  err => err.statusCode || 500,
		type: 'application/json',
		stringify: (err, job) => JSON.stringify ({
			success: false, 
			id: job.uuid,
			dt: new Date ().toJSON (), 
                })
	}),

	on: {
		start: job => {
			job.uuid = Math.random ()
		}
	},

})
```
# Constructor
The signature here is just like the [parent class](https://github.com/do-/node-doix/wiki/JobSource). Only some specific option added, see below.

## Options
| Name | Description
| ---- | -- |
| `on` | a bag of event handlers (inherited)
| `location` | common prefix to URLs of all requests processed, like Apache httpd's [<Location> directive](https://httpd.apache.org/docs/current/mod/core.html#location). Cannot be set with `filter`.
| `filter` | an `HttpRequestContext => Boolean` general function detecting whether this JobSource must process the incoming message (normally, `location` should be set)
| `methods` | Array of [HTTP method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) names. Requests with methods not in list are rejected with the [405 Method Not Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/405) error
|`reader`| An [HttpParamReader](HttpParamReader) instance. Used to read logical business method parameters (`job.rq`) from the physical `job.http.request`.
|`writer`| An [HttpResultWriter](HttpResultWriter) instance. Used to write logical business method result (`job.result`) into the  physical `job.http.response`.
|`dumper`| Another (or maybe the same) [HttpResultWriter](HttpResultWriter) instance. Used to write (`job.error`) caught into  `job.http.response`.

# Methods
## `check (job)`
Verifies the `job` prior to even trying to fetch any logical parameters. In the default implementation, only checks for `job.http.request.method` to be in the `methods` list, otherwise schedules throwing an error with `{statusCode: 405}` by the end of handling the `start` event. May be altered to perform some additional transport (but not business) level security checks.

## `returnResponse (job)`
Uses the `writer` to return an HTTP response based on `job.result`.

## `returnError (job)`
Uses the `dumper` to return an HTTP response based on `job.error`. Schedules setting `job.error` to `undefined` by the end of handling the `error` event, so the caller can launch asynchronous `process ()` safely without `catch`ing possible errors that are already handled.

## `process (http)`
As in any `JobSource`, creates a new `Job` instance based on current context (here, `HttpRequestContext`), sets its event handlers and launches the execution. For `HttpJobSource`, those handlers include parsing http request and writing http response (for details, see above).