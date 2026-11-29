# The this Keyword in JavaScript

**`this`** refers to the value connected to the way a function is called. Its value can change depending on the call.

## 1. this inside an object method

When a method is called through an object, `this` normally refers to that object.

```javascript
const user = {
    name: "Ali",
    greet() {
        console.log(this.name);
    }
};

user.greet();
```

**Output:**
```
Ali
```

## 2. this inside a regular function

In strict mode, a regular function called by itself has `this` set to `undefined`.

```javascript
"use strict";

function showThis() {
    console.log(this);
}

showThis();
```

**Output:**
```
undefined
```

## 3. this inside an arrow function

Arrow functions do not create their own `this`. They use `this` from the surrounding scope.

```javascript
const user = {
    name: "Ali",
    greet() {
        const show = () => console.log(this.name);
        show();
    }
};

user.greet();
```

**Output:**
```
Ali
```

## 4. call(), apply(), and bind()

These methods can set `this` for regular functions.

```javascript
function introduce(city) {
    console.log(`${this.name} from ${city}`);
}

const user = { name: "Ali" };

introduce.call(user, "Quetta");
introduce.apply(user, ["Quetta"]);

const bound = introduce.bind(user);
bound("Quetta");
```

**Output:**
```
Ali from Quetta
Ali from Quetta
Ali from Quetta
```

## 5. this with a constructor

When a function is called with `new`, `this` refers to the new object being created.

```javascript
function Student(name) {
    this.name = name;
}

const student = new Student("Ali");
console.log(student.name);
```

**Output:**
```
Ali
```

## 6. Important rules

- In an object method, `this` usually refers to the object before the dot.
- In a strict-mode regular function called alone, `this` is `undefined`.
- Arrow functions use `this` from their surrounding scope.
- `call()`, `apply()`, and `bind()` can set `this` for regular functions.
- A constructor called with `new` uses `this` for the new object.

