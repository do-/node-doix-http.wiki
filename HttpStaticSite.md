`HttpStaticSite` is a message processor compatible with [HttpRouter](HttpRouter) to form together a server publishing a given filesystem catalog as a Web site.

For URL matching directories, the `index` local filename is appended. For URL matching files (after that optional appending), the corresponding file bodies are returned. Otherwise, [404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) is thrown.

No caching, compression, security checks, rewrite rules, proxying, per location configuration etc. is implemented. Under heavy load, performance problems may arise.

This is a simplest HTTP server designed for local development, testing and some demo purposes only.