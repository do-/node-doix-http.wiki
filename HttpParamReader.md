`HttpParamReader` is a helper object for filling up [Job](https://github.com/do-/node-doix/wiki/Job) `request` property with parameter values read from an HTTP request.

Normally, it must be used as [WebService](WebService)'s `reader` option:

```js
    new WebService (app, {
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
| `merger`| [ObjectMerger](https://github.com/do-/node-subclassable-object-merger/wiki) | custom tool for merging together data read from different parts of the request |

# Methods

Normally, no method described below should be called directly. [WebService](WebService) calls `process ()`, it invokes all other.

## `readSearchParams (job)`

Parses `job.http.request.url` search parameters and stores the obtained key-value pairs in `job.request`.

## `toReadBodyAsString (job)`

This asynchronous method fetches the request body with `job.http.getBodyAsString ()`, parses it with `from.bodyString` function and merges the result into `job.request`.

## `process (job)`

If `from.searchParams` is `true`, invokes `readSearchParams (job)` to scan query parameters immediately.

If `from.bodyString` is set, registers `toReadBodyAsString (job)` to be called on the job's `init`.