`HttpParamReader` is a helper object for filling up [Job](https://github.com/do-/node-doix/wiki/Job) `rq` property with parameter values read from an HTTP request.

Normally, it must be used as [HttpJobSource](HttpJobSource)'s `reader` option:

```js
    new HttpJobSource (app, {
    //...
	reader: new HttpParamReader ({
		from: {
			searchParams: true,
			bodyString: s => JSON.parse (s),
		},
             // merger: ...
	})
    //...
    })
```
# Constructor
The only parameter here is a bag of options:
## Options
| Name | Type | Description
| ---- | -- | -- |
| `from` | `Object` | what parts of HTTP requests must be read and how
| `from.searchParams` | `Boolean` | whether to parse the URL query string
| `from.bodyString` | `String => Object` | how to read the HTTP request body (if any)
| `merger`| [ObjectMerger](ObjectMerger) | custom tool for merging together data read from different parts of the request |

# Methods

Normally, no method described below should be called directly. [HttpJobSource](HttpJobSource) calls `process ()`, it invokes all other.

## `readSearchParams (job)`

Parses `job.http.request.url` search parameters and stores the obtained key-value pairs in `job.rq`.