# 5. Hoisting in JavaScript

Hoisting describes how JavaScript processes declarations before executing code in a scope. It does not mean that source-code lines are physically moved.

## 5.1 `var` hoisting
A `var` declaration is hoisted and initialized with `undefined`.

```js
console.log(value); // undefined
var value = 10;
```

Conceptually:

```js
var value;
console.log(value);
value = 10;
```

## 5.2 `let` and `const` hoisting
Their declarations are also processed before execution, but they remain uninitialized in the Temporal Dead Zone until the declaration is reached.

```js
// console.log(age); // ReferenceError
let age = 16;
```

## 5.3 Function declaration hoisting
A function declaration can generally be called before its declaration in the same scope.

```js
sayHello(); // Hello

function sayHello() {
  console.log("Hello");
}
```

## 5.4 Function expressions
A function expression assigned to `let` or `const` cannot be called before the variable is initialized.

```js
// greet(); // ReferenceError
const greet = function () {
  console.log("Hi");
};

greet(); // Hi
```

## 5.5 Comparison

| Declaration | Hoisted? | Initialized for early use? | Early access |
|---|---|---|---|
| `var` | Yes | Yes, as `undefined` | `undefined` |
| `let` | Yes | No | ReferenceError |
| `const` | Yes | No | ReferenceError |
| Function declaration | Yes | Function is available | Can be called |

## Important
Declare variables before using them. Understanding hoisting helps explain JavaScript behavior, but relying on early access makes code harder to read.

---

## Additional detailed notes from the earlier hoisting/TDZ file

# 3. Hoisting and Temporal Dead Zone (TDZ)

## 3.1 Hoisting

Hoisting describes how JavaScript processes declarations before executing code in a scope. It does not mean that JavaScript physically moves source-code lines.

### `var` hoisting

A `var` declaration is hoisted and initialized with `undefined`.

```js
console.log(value); // undefined
var value = 10;
```

Conceptually, this behaves like:

```js
var value;
console.log(value);
value = 10;
```

### `let` and `const` hoisting

`let` and `const` declarations are also hoisted, but they are not initialized for use until execution reaches their declaration.

```js
// console.log(age); // ReferenceError
let age = 16;
```

## 3.2 Temporal Dead Zone (TDZ)

The TDZ is the period from entering a scope until a `let` or `const` declaration is initialized. Accessing the variable during this period causes a ReferenceError.

```js
{
  // TDZ for city begins when this block is entered
  // console.log(city); // ReferenceError
  let city = "Quetta";
  console.log(city); // Quetta
}
```

## 3.3 Hoisting comparison

| Declaration | Hoisted? | Initialized before declaration runs? | Early access |
|---|---|---|---|
| `var` | Yes | Yes, with `undefined` | Returns `undefined` |
| `let` | Yes | No | ReferenceError |
| `const` | Yes | No | ReferenceError |
| Function declaration | Yes, including function body availability | Yes | Can generally be called before its declaration |

## 3.4 Function declaration vs function expression

```js
sayHello(); // Works

function sayHello() {
  console.log("Hello");
}
```

A function expression assigned to `const` cannot be used before the declaration is initialized:

```js
// greet(); // ReferenceError
const greet = function () {
  console.log("Hi");
};
```

## 3.5 Important points

- Hoisting is about declaration processing, not moving code.
- `var` is initialized to `undefined`.
- `let` and `const` are inaccessible during the TDZ.
- `const` must have an initializer.
- Good practice: declare variables before using them.

## Hoisting: important differences

Hoisting describes how declarations are processed before code runs. It does not mean every variable can safely be used before its declaration.

```js
console.log(varName); // undefined
var varName = "Hello";

// console.log(letName); // ReferenceError
let letName = "World";
```

Function declarations can generally be called before their position in the source code:

```js
greet();

function greet() {
  console.log("Hello!");
}
```

Function expressions follow the rules of the variable declaration used to store them. For example, a function expression assigned to a `const` cannot be accessed before the initialization line.