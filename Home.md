# How to use
## Prerequisites
Make a directory, it's path will be referred as `root`. Place a file `${root}/Users.js`:
```js
module.exports = {
  getList:
    function () {
      return [{id: 1, label: 'Admin'}]
    },
}
```
That will be our application: the `Users` module implementing the sole `getList` method.
## Standalone Web Server
