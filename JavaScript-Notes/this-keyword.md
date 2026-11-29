# The this Keyword in JavaScript

**Definition:** The `this` keyword refers to a value determined mainly by how a function is called. It is not always the object or function in which the word appears.

## 1. this in an object method

When a regular method is called through an object, `this` normally refers to the object before the dot.

```js
const user = {
  name: "Ali",
  greet() {
    console.log(this.name);
  }
};

user.greet();
```
**Output**
```text
Ali
```

## 2. this in a regular function

In strict mode, a regular function called by itself has `this` equal to `undefined`.

```js
"use strict";

function showThis() {
  console.log(this);
}

showThis();
```
**Output**
```text
undefined
```

In a non-strict browser script, a standalone regular function may receive the global object instead. The exact behavior depends on the environment and call.

## 3. this in an arrow function

Arrow functions do not create their own `this`. They use `this` from the surrounding scope.

```js
const user = {
  name: "Ali",
  greet() {
    const show = () => console.log(this.name);
    show();
  }
};

user.greet();
```
**Output**
```text
Ali
```

**Important:** An arrow function used as an object property does not automatically get the object as its `this`.

## 4. call(), apply(), and bind()

These methods set the `this` value for a regular function.

- `call()` calls the function and passes arguments separately.
- `apply()` calls the function and passes arguments in an array.
- `bind()` returns a new function with `this` fixed for later calls.

```js
function introduce(city) {
  console.log(`${this.name} from ${city}`);
}

const user = { name: "Ali" };

introduce.call(user, "Quetta");
introduce.apply(user, ["Quetta"]);

const boundIntroduce = introduce.bind(user);
boundIntroduce("Quetta");
```
**Output**
```text
Ali from Quetta
Ali from Quetta
Ali from Quetta
```

## 5. this with a constructor

When a constructor function is called with `new`, `this` refers to the newly created object.

```js
function Student(name) {
  this.name = name;
}

const student = new Student("Ali");
console.log(student.name);
```
**Output**
```text
Ali
```

## 6. Important rules

- In a regular object method call, `this` usually refers to the object before the dot.
- A regular function's `this` depends on the call site.
- In strict mode, a standalone regular function has `this === undefined`.
- Arrow functions inherit `this` from their surrounding scope.
- `call()` and `apply()` call a function immediately; `bind()` returns a new function.
- A function called with `new` uses `this` for the new object.
