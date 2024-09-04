`CookieSession` is a base for implementing [cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cookie) based session lifecycles with various state storage mechanisms, such as:

| module | user info store |
| - | - |
|[doix-http-cookie-redis](https://github.com/do-/node-doix-http-cookie-redis)| [Redis](https://redis.io/)
|[doix-http-cookie-jwt](https://github.com/do-/node-doix-http-cookie-jwt)| [JSON Web Tokens](https://jwt.io/)

Instances of such descendant classes are companion objects for [WebService](https://github.com/do-/node-doix-http/wiki/WebService).

``` js
class MyCookieSession extents CookieSession {/*...*/}

const myWebService = new WebService (myApp, {/*...*/})

new MyCookieSession ({/*...*/}).plugInto (myWebService)
```

# Constructor
The only parameter is the bag of options, to be copied to eponymous instance properties. To be defined in subclasses.

```
class extends CookieSession {
  constructor (options = {}) {
    super ({
//    name: ...,
      ...options
    })
}
```

## Options
| Name | Type | Description |
| - | - | - |
| `name` | `String` | The name to be used in [Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cookie) and [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) HTTP headers
| `ttl` | `Number` | Session time to live, in minutes
| `attr` | `Object` | `{httpOnly:true}` by default, options for [cookie.serialize](https://www.npmjs.com/package/cookie#cookieserializename-value-options). Must not contain `expires` nor `maxAge`.


# Methods
## Workflow integration
### `plugInto (ws)`
This method sets the `CookieSession` instance as a session provider for the given [WebService](https://github.com/do-/node-doix-http/wiki/WebService) by adding listeners to its events:
* `readRequest` at `'init'`;
* `writeResponse` at `'end'`.

## HTTP protocol interaction
### `readRequest (job)`
This asynchronous method sets `job.user` based on `job.http.request.headers ['Cookie']` and the store.

### `writeResponse (job)`
This asynchronous method routes to:
* `writeAnonResponse` for an empty `job.user`;
* `writeAuthResponse` otherwise.

### `writeAnonResponse (job)`
This asynchronous method cleans up the store and sets the empty value as a cookie in `job.http.response.headers`.

### `writeAuthResponse (job)`
This asynchronous method updates the `job.user` info in the store and sets the session ID as a cookie in `job.http.response.headers`.

### `setHeader (http, value)`
This synchronous method used by both `write*Response ` actually sets the HTTP `Set-Cookie` header using `job.http` and the required `value`.

## Session ID maintenance
### `setSessionId (id, job)`
This asynchronous method set the session ID to the [job](https://github.com/do-/node-doix/wiki/Job) instance.

### `getIncomingSessionId (job)`
This asynchronous method fetches the (previously set) session ID from the [job](https://github.com/do-/node-doix/wiki/Job) instance.

### `getNewSessionId (job)`
This asynchronous method generates the new session ID for a given `job` (provided that the incoming HTTP request don't have one, but the response must belong to a session). Defaults to [crypto.randomUUID ()](https://nodejs.org/docs/latest/api/crypto.html#cryptorandomuuidoptions).

### `getOutgoingSessionId (job)`
This asynchronous method fetches the session ID to be set in the [job](https://github.com/do-/node-doix/wiki/Job).http.response.headers. In the default implementation, this is `getIncomingSessionId` or `getNewSessionId` when the former is undefined.

## User info store
### `getDb (job)`
This abstract method must fetch from the given `job` what is supposed to be the storage of actual sessions: normally, a connection to some database. By default, does nothing and may be left so (if the user information is completely contained by the cookie value).

### `storeUser (id, user, db)`
This asynchronous method stores the `user` information into the store `db` by the session `id`.

### `getUserBySessionId (id, db)`
This asynchronous method fetches the user information from the store `db` by the session `id`.

### `finishSession (id, db)`
This asynchronous method deletes everything related to the session `id` from the store `db`.