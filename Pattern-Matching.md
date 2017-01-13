# Path Matching

Express-like path matching (and parameter extraction) can be achieved by using [path-to-regexp](https://www.npmjs.com/package/path-to-regexp) and a simple helper:

```js
const Rowan = require('rowen').Rowan;
const pathToRegexp = require('path-to-regexp');

class App extends Rowan {
  get(path, handler, ...handlers) {
    this.method("GET", path, handler, ...handlers);
  }

  method(method, path, handler, ...handlers) {
    let keys = [];
    var exp = pathToRegexp(path, keys);

    let methodHandler = (ctx) => {
      if (ctx.req.method != method) {
        return false;
      }
      let match = (ctx.req.path) ? exp.exec(ctx.req.path) : null;
      if (match == null) {
        return false;
      }
      ctx.req.params = ctx.req.params || {};
      for (let i = 0; i < keys.length; i += 1) {
        ctx.req.params[keys[i].name] = match[i + 1];
      }
      return true;
    };

    this.use(function (ctx) {
      return Rowan.chain(undefined, ctx, [methodHandler, handler, ...handlers]);
    });
  }
}

let app = new App();

app.get("/foo/:id", (ctx) => {
  console.log(`GET foo with params:`, ctx.req.params);
  return false; // stop
});

async function main() {
  await app.process({ req: { method: "GET", path: "/foo/123"} });
};

main();
```



