# 20. The `this` Keyword

The value of `this` depends mainly on how a function is called.

## 20.1 Object method

When a function is called as a method of an object, `this` normally refers to the object before the dot.

```js
const user = {
  name: "Ali",
  greet() {
    console.log(this.name);
  }
};

user.greet(); // Ali
```

## 20.2 Regular function

In strict mode, a regular function called by itself has `this` set to `undefined`.

```js
"use strict";

function showThis() {
  console.log(this);
}

showThis(); // undefined
```

## 20.3 Arrow functions

Arrow functions do not create their own `this`. They use `this` from the surrounding lexical scope.

```js
const user = {
  name: "Ali",
  greet() {
    const show = () => console.log(this.name);
    show();
  }
};

user.greet(); // Ali
```

## 20.4 `call()`, `apply()`, and `bind()`

These methods can set `this` for regular functions.

```js
function introduce(city) {
  console.log(`${this.name} from ${city}`);
}

const user = { name: "Ali" };

introduce.call(user, "Quetta");
introduce.apply(user, ["Quetta"]);

const bound = introduce.bind(user);
bound("Quetta");
```

Arrow functions cannot have their `this` changed using these methods.
