# Methods
## Top level
### `process (response)`
This method is servicing incoming HTTP messages as a whole. For compatibility with [HttpRouter](https://github.com/do-/node-protocol-agnostic-router/wiki/HttpRouter), this method is aliased as `[Router.PROCESS_MESSAGE]`.

For a given [http.ServerResponse](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse), it:
* creates an [`HttpRequestContext`](https://github.com/do-/node-http-server-tools) (see `createHttpContext` below)
* [creates](https://github.com/do-/node-doix/wiki/JobSource#createjob-request--) a [Job](https://github.com/do-/node-doix/wiki/Job) based on parameters fetched from [`response.req`](https://nodejs.org/docs/latest/api/http.html#responsereq)
* writes out the [job.outcome ()](https://github.com/do-/node-doix/wiki/Job#outcome-) as the HTTP response.

If an error occurs and is not properly handled, as a last resort, the `response` is closed with `statusCode = 500`.

## Reading Parameters

### `createHttpContext (response)`
For a given [http.ServerResponse](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse), this method returns the corresponding [`HttpRequestContext`](https://github.com/do-/node-http-server-tools) instance using the current configuration. The result is checked out with `validateHttpContext`: in case of error it's both written in the HTTP response and thrown away.

#### `validateHttpContext (http)`
This method is called for the freshly created [`HttpRequestContext`](https://github.com/do-/node-http-server-tools) before fetching its body. It must either do nothing or throw a 4xx [http error](https://www.npmjs.com/package/http-errors) if the request is somehow unacceptable.

In the default implementation, just calls `validateHttpMethod`.

##### `validateHttpMethod (http)`
Check for `http.request.method` to be present in `this.methods` and throws [405 Method Not Allowed](https://developer.mozilla.org/ru/docs/Web/HTTP/Status/405) if it is missing from there.

### `onJobInit (job)`
This asynchronous method, called just after the [job](https://github.com/do-/node-doix/wiki/Job) is created, fetches the request body and fills in `job.request` with incoming parameters.

#### `getRequest (http)`
This method, called by `onJobInit`, returns the object of parameters to be merged into `job.request`. In the default implementation, it's `{...bodyParams, ...searchParams, ...pathParams}`. Can be both overridden in the derived class or set as a configuration parameter.

## Writing Result

### `onJobEnd (job)`
This asynchronous method, called after the [job](https://github.com/do-/node-doix/wiki/Job) successfully called the business method and all `end` event handlers finished. It tries to write `job.result` as the HTTP response.

### `onJobError (job)`
This asynchronous method, called after some error occurred during the [job](https://github.com/do-/node-doix/wiki/Job) business method call or processing its results. `onJobError` tries to write `job.error` as the HTTP response.