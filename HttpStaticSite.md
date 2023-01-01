`HttpStaticSite` is a message processor compatible with [HttpRouter](HttpRouter) to form together a server publishing a given filesystem catalog as a Web site.

For URL matching directories, the `index` local filename is appended. For URL matching files (after that optional appending), the corresponding file bodies are returned. Otherwise, [404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) is thrown.

No caching, compression, security checks, rewrite rules, proxying, per location configuration etc. is implemented. Under heavy load, performance problems may arise.

This is a simplest HTTP server designed for local development, testing and some demo purposes only.

# Constructor

```js
const {HttpRouter, HttpStaticSite} = require ('doix-http')

const sts = new HttpStaticSite ({
    root: '~/my_site',
//  index: 'index.html',
}).on (
  'error', // be SURE to set something here
  e => console.error (e)
) 

const router = new HttpRouter ({
    listen: {port: 8000},
//  server: ...
})
  .add (sts)

router.listen ()
```

The only parameter here is the bag of options.

## Options
| Name | Description
| ----------| - 
| `root` | path to the directory to publish, like httpd's [`DocumentRoot`](https://httpd.apache.org/docs/current/mod/core.html#documentroot)
| `index` | index file name (only one, constant), `'index.html'` by default, like httpd's [`DirectoryIndex`](https://httpd.apache.org/docs/current/mod/mod_dir.html#directoryindex)

# Events
## `error`
Emitted with each erroneous response. The payload here is the Error caught. In the current version, its `message` is always `"'Not found: ${path}"`.

CAUTION: as node.js takes [special care](https://nodejs.org/docs/latest/api/events.html#error-events) on events named like this, not setting a handler here may take down the entire server.