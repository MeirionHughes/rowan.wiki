Unlike Express middleware, which requires a call to `next()` to _continue execution_, Rowan handlers have to explicitly return false to _terminate execution_. 

One place where this difference is most noticeable is with routes. It is possible to simplify the usage by having context methods return `false` (or an error). i.e. 

```js
class Context {
  constructor(path) {
    this.path = path;
  }
  async send(value) {
    // await something
    console.log(value);
    return false; // or error 
  }
}
```

then with, for instance, [route handlers](https://github.com/MeirionHughes/rowan/wiki/Pattern-Matching) you can do

```js
app.get("/foo", async (ctx) => {
  return await ctx.send("Hello");
});

app.get("/bar", async (ctx) => {
  return await ctx.send("World");
});

app.process(new Context("/foo"));
app.process(new Context("/bar"));
```

> Hello <br>
> World