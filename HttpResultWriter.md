`HttpResultWriter` is a helper object for formatting [Job](https://github.com/do-/node-doix/wiki/Job)'s business method result as an HTTP response.

The `stringify` function is applied unless the result is a [Readable stream](https://nodejs.org/api/stream.html#readable-streams).

Normally, it must be used as [WebService](WebService)'s `writer` and `dumper` options:

```js
    new WebService (app, {
    //...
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
			id: job.id,
			dt: new Date ().toJSON (), 
                })
	}),
    //...
    })
```
# Constructor
The only parameter here is a bag of options:
## Options
| Name | Type | Description
| ---- | -- | -- |
| `code` | `String` or `Function` | the HTTP response status [code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) 
| `type` | `String` or `Function` | 1st part of the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value
| `encoding` | `String` or `Function` | aka charset: 2nd part of the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header value. Currently, only encodings [supported](https://nodejs.org/docs/latest/api/buffer.html#buffers-and-character-encodings) by Buffer are allowed. `'utf-8'` by default
| `stringify` | `Function` | value to String transformer

All functions mentioned here are called with two parameters:
* `job.result` (for writer) or `job.error` (for dumper);
* `job`.

# Methods
## `process (job)`
Calls `stringify` and passes its result to [HttpRequestContext](HttpRequestContext)' `writeString` along with `{code, type, encoding}` options.