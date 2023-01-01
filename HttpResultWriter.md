`HttpResultWriter` is a helper object for formatting [Job](https://github.com/do-/node-doix/wiki/Job)'s business method result as an HTTP response.

Normally, it must be used as [HttpJobSource](HttpJobSource)'s `writer` and `dumper` options:

```js
    new HttpJobSource (app, {
    //...
	writer: new HttpResultWriter ({
		type: 'application/json',
		stringify: content => JSON.stringify ({
			success: true, 
			content: content, 
                })
	}),

	dumper: new HttpResultWriter ({
		code: 500,
		type: 'application/json',
		stringify: (err, job) => JSON.stringify ({
			success: false, 
			id: job.uuid,
			dt: new Date ().toJSON (), 
                })
	}),
    //...
    })
```
