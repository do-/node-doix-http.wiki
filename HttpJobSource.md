`HttpJobSource` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs for each HTTP request caming from an [HttpRouter](HttpRouter).

It is presumed to be configurable enough to be used as is in most cases, though some applications may need to subclass it.

```js
const svc1 = new HttpJobSource (app, {

	test: ({request: {url}}) => url.indexOf ('/_back/?') === 0,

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
		code: 500,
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
