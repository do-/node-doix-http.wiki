`HttpRouterEventLogger` is an [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant for tracking and logging [HttpRouter](HttpRouter)'s lifecycle.

# Constructor

Normally, this object is created automatically with [HttpRouter](HttpRouter), when its `logger` option is set.

# Properties
| Name  | Description
| ------| -- |
| `now` | [`Date.now ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) for the moment of creation (inherited)
| `router` | the observed [`HttpRouter`](HttpRouter) instance
| `logger` | the provided `logger`
| `prefix` | `router.uuid`

# Methods
## `startMessage ()`
Returns `{level: 'info', message: prefix + 'started listening for HTTP at ${listenOptions}'}`.

## `errorMessage (error)`
Returns `{level: 'error', message: prefix + error}`. For real Errors, the stack trace is linearized to fit in one text file line (to grep on later).