`HttpRequestContext` is a container object holding a pair of HTTP [`request`](https://nodejs.org/docs/latest/api/http.html#http_class_http_clientrequest) and [`response`](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse) came together with the HTTP server's [`request` event](https://nodejs.org/docs/latest/api/http.html#event-request).

# Constructor
Instances of this class are created by [HttpRouter](HttpRouter)s. To other piece of code should call this constructor.

# Properties
| Name | Description
| ----------| - 
| `request` | the [`ClientRequest`](https://nodejs.org/docs/latest/api/http.html#http_class_http_clientrequest) to get parameters from
| `response` | the [`ServerResponse`](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse) to write results to
| `searchParams` | search parameters read from `request.url`, as an iterator over `[key, value]` pairs

# Methods
## `getBodyAsString ()`

This asynchronous method reads the `request` body and returns it as a `String`.

Currently, only the `utf-8` encoding is supported.