![584023-200](https://cloud.githubusercontent.com/assets/3584509/21929203/1ffa1db6-d987-11e6-8e07-77a6131097af.png)

#Introduction

Rowan is a lightweight task chaining library, that can be used to create a middleware-based context processing system. 

#Getting Started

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


