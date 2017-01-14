# Overview
A Handler is either a *TaskHandler* or an *ErrorHandler* or a *Processor*

* *TaskHandler* is a *single*-parameter function, only called if there is _no_ error, that returns either
  * sync: `void | boolean | Error` or
  * async: `Promise<void | boolean | Error>`,

* A *ErrorHandler* is *two*-parameter TaskHandler that will only be called if there has been an error thrown or returned. 

* A *Processor* is a object containing a method `process` that will be called with or without an error

#Examples

A handler that returns nothing will have no effect to the execution sequence
```js
function (ctx){ }
```

declaring an async function (or returning a promise) will be correctly awaited until resolved. 
```js
async function (ctx){ }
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

returning anything other than a boolean or Promise -_or a Promise that resolves to anything other than a boolean_- is considered to be an error. When an error has been raised, only error handlers will be called from that point on. 
```js
app.use((_)=>"error", (_)=>"skipped"), (_, err)=>console.log("error", err);
```

returning `true` within an error handler clears the error and returns execution to normal handlers. 

```js
app.use((_)=>"error");
app.use((_,err)=>true, (_,err)=>"unreachable"));
app.use((_)=>console.log("onward!");
```

you can also throw exceptions and the system will catch and propagate through to the error handlers.  
```js
app.use((_)=> throw Error("oops"));
```


