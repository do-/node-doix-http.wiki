`CookieSession` is an abstract class considered to be a boilerplate for [cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cookie) based session lifecycles with various state storage mechanisms, such as:

| module | user info store |
| - | - |
|[doix-http-cookie-redis](https://github.com/do-/node-doix-http-cookie-redis)| [Redis](https://redis.io/)
|[doix-http-cookie-jwt](https://github.com/do-/node-doix-http-cookie-jwt)| [JSON Web Tokens](https://jwt.io/)

# Constructor
The only parameter is the bag of options, to be copied to eponymous instance properties. To be defined in subclasses. See also the [superclass options](https://github.com/do-/node-doix-http/wiki/Cookie#options-properties).

