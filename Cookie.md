`Cookie` is a helper class representing a single [HTTP Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cookie) through multiple HTTP requests and responses regardless of all other headers, including different cookies.

This piece of code is not directly related to the rest of the `doix` API and is considered as a boilerplate to implement cookie based session lifecycles with various state storage mechanisms: such as [doix-http-cookie-redis](https://github.com/do-/node-doix-http-cookie-redis).

# Constructor
The only parameter is the bag of options, to be copied to eponymous instance properties.

## Options (==properties)
| Name | Default | Description | Note
| ---- | -- | -- | -- |
| `name` | `'sid'` | name of the cookie |
| `ttl` | 60 | time to live, in minutes | don't affect the output, see `setRaw`

# Methods
## `getRaw (request)`
Returns the raw string value of a cookie with `this.name` from a given HTTP[S] [request](https://nodejs.org/docs/latest/api/http.html#class-httpclientrequest). May return `null` or `''`.

## `setRaw (response, value)`
Sets the given raw string value for a cookie with `this.name` in a given [response](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse). 

The [`HttpOnly`](https://owasp.org/www-community/HttpOnly) flag is always set. 

As of this writing, `this.ttl` is not used, so, `setRaw` sets only browser session cookies. The `ttl` option is reserved to be used elsewhere.