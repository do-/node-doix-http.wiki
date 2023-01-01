`HttpRequestContext` is a container object holding a pair of HTTP [`request`](https://nodejs.org/docs/latest/api/http.html#http_class_http_clientrequest) and [`response`](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse) came together with the HTTP server's [`request` event](https://nodejs.org/docs/latest/api/http.html#event-request).

It features some helper methods for reading request parameters and formatting the response.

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

This method can be called only once per instance: it doesn't store the content read, so, second time it must fail on an attempt to read from a closed stream.

It doesn't check for `request.method`, so it's the caller's responsibility to never use it with GET, HEAD etc. requests. 

## `writeStream (readable, options)`

If response headers are already [sent](https://nodejs.org/docs/latest/api/http.html#responseheaderssent), does nothing.

Otherwise, writes HTTP headers and sends the provided [`readable`](https://nodejs.org/docs/latest/api/stream.html#readable-streams) stream as the `response` body.

### Options
| Name | Default | Description
| ----------| - | - 
| `code` | `200` | the HTTP response status [code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) 
| `type` | `application/octet-stream` | the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value

## `writeBuffer (buffer, options)`

If response headers are already [sent](https://nodejs.org/docs/latest/api/http.html#responseheaderssent), does nothing.

Otherwise, writes HTTP headers and sends the provided [`buffer`](https://nodejs.org/docs/latest/api/buffer.html) as the `response` body.

This method mostly forwards its arguments to `writeStream`, but also sets the [Content-Length](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Length) header.

### Options
| Name | Default | Description
| ----------| - | - 
| `code` | `200` | the HTTP response status [code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) 
| `type` | `application/octet-stream` | the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value

## `writeString (string, options)`

If response headers are already [sent](https://nodejs.org/docs/latest/api/http.html#responseheaderssent), does nothing.

Otherwise, writes HTTP headers and sends the provided string as the `response` body.

### Options
| Name | Default | Description
| ----------| - | - 
| `code` | `200` | the HTTP response status [code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) 
| `type` | `text/plain` | 1st part of the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value
| `encoding` | `utf-8` | aka charset: 2nd part of the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value. Currently, only encodings [supported](https://nodejs.org/docs/latest/api/buffer.html#buffers-and-character-encodings) by Buffer are allowed.