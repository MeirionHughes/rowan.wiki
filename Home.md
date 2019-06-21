![584023-200](https://cloud.githubusercontent.com/assets/3584509/21929203/1ffa1db6-d987-11e6-8e07-77a6131097af.png)

[This is old... needs updating]

# Introduction

Rowan is a lightweight task chaining library, that can be used to create a middleware-based context processing system. 

# Getting Started

Creating a Rowan app is simple: 

```js
const Rowan = require('rowan').Rowan;
const app = new Rowan();

app.use((ctx)=>{
  ctx.name = ctx.name.toUpperCase();
});

app.use((ctx)=>{
  console.log(ctx.name);
});

app.process({name:"john doe"});
```

# Handlers
A Handler is either a *TaskHandler* or an *ErrorHandler* or a *Processor*

* *TaskHandler* is a *single*-parameter function, only called if there is _no_ error, that returns either
  * sync: `void | boolean | Error` or
  * async: `Promise<void | boolean | Error>`,

* A *ErrorHandler* is *two*-parameter TaskHandler that will only be called if there has been an error thrown or returned. 

* A *Processor* is a object containing a method `process` that will be called with or without an error

#Handler Usage Examples

A handler that returns nothing will have no effect to the execution sequence
```js
app.use((ctx)=>{});
```

declaring an async function (or returning a promise) will be correctly awaited until resolved. 
```js
app.use(async (ctx)=>{await new Promise(r => setTimeout(r, 1000));});
```

using a list of handlers creates a _chain_
```js
app.use((_)=>console.log("first"), (_)=>console.log("second"));
app.use((_)=>console.log("third"));
```

returning `false` terminates execution of _the current chain_
```js
app.use((_)=>false, (_)=>console.log("unreachable"));
app.use((_)=>console.log("reachable");
```

returning `false` on the **last** handler terminates execution of _the **parent** chain_
```js
app.use((_)=>{}, (_)=>false);
app.use((_)=>console.log("unreachable");
```

any value, other than boolean, returned by a handler is considered to be an error. 
```js
app.use((_)=>"error");
```

When an error has been raised, only ErrorHandlers will be called, while TaskHandlers ignored.  
```js
app.use((_)=>"error", (_)=>"skipped"), (_, err)=>console.log("error", err);
```

However, processors  will be called regardless of whether there is an error. 
```js
app.use({
  process: (ctx, err) => {
    console.log((err == undefined) ? err : ctx);
  }
});
```

returning `true` within an error handler clears the error and returns execution to normal handlers. 

```js
app.use((_)=>"error");
app.use((_,err)=>true, (_,err)=>"unreachable"));
app.use((_)=>console.log("onward!");
```

the executor will catch exceptions and propagate them through error handlers. 
```js
app.use((_)=> throw Error("oops"));
app.use((_,err)=>console.log(err.message));
```

you can call the executor manually via the static `Rowen.execute` function
```js
app.use({
  process: async function (ctx, err) {
    let ctx2 = { foo: ctx.bar };
    return await Rowan.execute(ctx2, undefined, [
      (x) => { console.log(x.foo); },
    ]);
  }
});
```

you can nest Rowan instances. Again, if the last handler in `sub` returns false, then the parent (`app`) will terminate. 

```js
let sub = new Rowan();
sub.use((_)=>false);
app.use(sub);
app.use((_)=>console.log("unreachable");
```

an error that remains unhandled through the chain will be thrown at the end. 
```js
app.use(()=>throw Error("catch me"));

try {
  await app.process({});
}catch(err){
  console.log(err);
}
```

an alternative to returning false to terminate the middleware / chains is to set a `$done` variable on the context: 
```js
app.use((ctx)=>ctx.$done=true);
```
Which is useful for forcing processing to terminate in highly nested routers




