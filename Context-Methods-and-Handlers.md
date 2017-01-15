Unlike Express middleware, which requires a call to `next()` to _continue execution_, Rowan handlers have to explicitly return false to _terminate execution_. 

One place where this difference is most noticeable is with routes. It is possible to simplify the usage by having context methods return `false` (or an error). i.e. 

```js
class Context {
  constructor(req) {
    this.req = req;
  }
  async send(value) {
    // await something
    console.log(value);
    return false; // or error 
  }
}
```

then with, for instance, a [route handlers](https://github.com/MeirionHughes/rowan/wiki/Pattern-Matching) App you can do

```js
const app = new App();

app.get("/foo", async (ctx) => {
  return await ctx.send("Hello");
});

app.get("/bar", (ctx) => ctx.send("World"));

app.process(new Context({method: "GET", path:"/foo"}));
app.process(new Context({method: "GET", path:"/bar"}));
```

> Hello <br>
> World