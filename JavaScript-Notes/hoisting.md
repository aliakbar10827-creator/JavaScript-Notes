# 5. Hoisting in JavaScript

Hoisting is JavaScript's behavior of processing declarations before executing the code in a scope. It does not physically move code lines.

## 5.1 `var` Hoisting

A `var` declaration is hoisted and initialized with `undefined`. Its assigned value is given when execution reaches the assignment.

```js
console.log(name);
var name = "Ali";
```

**Output:**
```
undefined
```

## 5.2 `let` and `const` Hoisting

`let` and `const` declarations are also hoisted, but they cannot be accessed before their declaration is initialized. Accessing them early causes a `ReferenceError`.

```js
// console.log(age); // ReferenceError
let age = 16;

console.log(age);
```

**Output:**
```
16
```

## 5.3 Temporal Dead Zone (TDZ)

The Temporal Dead Zone is the time between entering a scope and initializing a `let` or `const` variable. During this time, the variable cannot be accessed.

```js
{
    // console.log(city); // ReferenceError
    let city = "Quetta";
    console.log(city);
}
```

**Output:**
```
Quetta
```

## 5.4 Function Declaration Hoisting

A function declaration can be called before it appears in the code because the function declaration is available before execution reaches its position.

```js
greet();

function greet() {
    console.log("Hello Ali");
}
```

**Output:**
```
Hello Ali
```

## 5.5 Function Expression Hoisting

A function expression stored in a `let` or `const` variable cannot be called before that variable is initialized.

```js
// sayHi(); // ReferenceError

const sayHi = function () {
    console.log("Hi Ali");
};

sayHi();
```

**Output:**
```
Hi Ali
```

## 5.6 Hoisting Comparison

| Declaration | Hoisted? | Can be accessed before declaration? |
|---|---|---|
| `var` | Yes | Yes, returns `undefined` |
| `let` | Yes | No, causes ReferenceError |
| `const` | Yes | No, causes ReferenceError |
| Function declaration | Yes | Yes, can be called |

## Important Points

- Hoisting is about how JavaScript processes declarations, not physically moving code.
- `var` is initialized with `undefined`.
- `let` and `const` stay in the Temporal Dead Zone until initialized.
- Function declarations can generally be called before their declaration.
- Function expressions follow the hoisting rules of the variable used to store them.
- Good practice: declare variables before using them.
