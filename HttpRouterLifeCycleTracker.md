`HttpRouterLifeCycleTracker` is a [LifeCycleTracker](https://github.com/do-/node-doix/wiki/LifeCycleTracker) descendant for tracking and logging [HttpRouter](HttpRouter)'s lifecycle.

# Constructor
Normally, this object is created automatically with [HttpRouter](HttpRouter), when its `logger` option is set.

# Methods
## `startMessage ()`
Returns `prefix` + 'started listening for HTTP at ${router.listenOptions}'