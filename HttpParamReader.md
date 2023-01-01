`HttpParamReader` is a helper object for filling up [Job](https://github.com/do-/node-doix/wiki/Job) `rq` property with parameter values read from an HTTP request.

Normally, it must be used as [HttpJobSource](HttpJobSource)'s `reader` option:

```js
    new HttpJobSource (app, {
    //...
	reader: new HttpParamReader ({
		from: {
			searchParams: true,
			bodyString: s => JSON.parse (s),
		}
	})
    //...
    })
```