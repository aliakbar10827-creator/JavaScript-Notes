# 12. Functions in JavaScript

**Short definition:** A function is a block of code that does a task. You can use it again whenever you need it.

**Important information:**
- Functions help you avoid writing the same code again and again.
- You can give information to a function using parameters and arguments.
- A function can send a value back using `return`.
- A function runs when it is called.

## 12.1 Function declaration

**Definition:** A function declaration creates a function using the `function` keyword and gives it a name.

**Syntax:**

```js
function functionName() {
  // code
}

functionName();
```

**Example:**

```js
function greet() {
  console.log("Hello");
}

greet();
```

**Output:**

```text
Hello
```

## 12.2 Function expression

**Definition:** A function expression creates a function and stores it in a variable.

**Example:**

```js
const greet = function () {
  console.log("Hello");
};

greet();
```

**Output:**

```text
Hello
```

**Important information:** The function is called using the variable name `greet`.

## 12.3 Arrow function

**Definition:** An arrow function is a shorter way to write a function. It uses the `=>` symbol.

**Example:**

```js
const add = (a, b) => {
  return a + b;
};

console.log(add(10, 5));
```

**Output:**

```text
15
```

**Short arrow function example:**

```js
const double = number => number * 2;

console.log(double(4));
```

**Output:**

```text
8
```

**Important information:**
- If there is only one parameter, you can leave out the parentheses.
- If the function has one expression, you can write it without curly braces and `return`.
- Arrow functions do not have their own `this` or `arguments`.

## 12.4 Parameters and arguments

**Definition:**
- **Parameters** are the names written in the function definition.
- **Arguments** are the actual values given when the function is called.

**Example:**

```js
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

**Output:**

```text
30
```

**Explanation:** `a` and `b` are parameters. `10` and `20` are arguments.

## 12.5 `return`

**Definition:** `return` sends a value back from a function and stops the function.

**Example:**

```js
function multiply(a, b) {
  return a * b;
}

const result = multiply(5, 4);
console.log(result);
```

**Output:**

```text
20
```

**Important information:**
- `return` gives a value back to the code that called the function.
- `console.log()` displays a value in the console.
- If a function does not return a value, it returns `undefined`.

**Example:**

```js
function greet() {
  console.log("Hello");
}

console.log(greet());
```

**Output:**

```text
Hello
undefined
```

## 12.6 Default parameters

**Definition:** A default parameter gives a value to a parameter when no argument is provided, or when the argument is `undefined`.

**Example:**

```js
function greet(name = "Guest") {
  console.log(`Hello ${name}`);
}

greet();
greet("Ali");
```

**Output:**

```text
Hello Guest
Hello Ali
```

## 12.7 Rest parameters

**Definition:** A rest parameter collects extra arguments into one array. It uses three dots (`...`).

**Example:**

```js
function addAll(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(addAll(10, 20, 30));
```

**Output:**

```text
60
```

**Important information:** The rest parameter must be the last parameter in the function.

## 12.8 Callback functions

**Definition:** A callback is a function passed to another function so that the other function can run it.

**Example:**

```js
function greet(callback) {
  console.log("Hello");
  callback();
}

function showWelcome() {
  console.log("Welcome");
}

greet(showWelcome);
```

**Output:**

```text
Hello
Welcome
```

## 12.9 Higher-order functions

**Definition:** A higher-order function is a function that takes another function as an argument or returns a function.

**Example:**

```js
function calculate(a, b, operation) {
  return operation(a, b);
}

const add = (x, y) => x + y;

console.log(calculate(10, 5, add));
```

**Output:**

```text
15
```

## 12.10 IIFE

**Definition:** IIFE means Immediately Invoked Function Expression. It is a function that runs as soon as it is created.

**Example:**

```js
(function () {
  console.log("I run immediately");
})();
```

**Output:**

```text
I run immediately
```

## 12.11 Function scope

**Definition:** Function scope means variables created inside a function can only be used inside that function.

**Example:**

```js
function test() {
  const name = "Ali";
  console.log(name);
}

test();
```

**Output:**

```text
Ali
```

**Important information:** Trying to use `name` outside the function causes a `ReferenceError`, because it is only available inside `test()`.

## 12.12 Lexical scope

**Definition:** Lexical scope means an inner function can use variables from the function around it.

**Example:**

```js
function outer() {
  const name = "Ali";

  function inner() {
    console.log(name);
  }

  inner();
}

outer();
```

**Output:**

```text
Ali
```

## 12.13 Closures

**Definition:** A closure happens when an inner function remembers and can still use variables from its outer function, even after the outer function has finished.

Closures are useful for remembering values and keeping some data private.

A full explanation and examples are in [Topic 19: Closures in JavaScript](../19-closures/README.md).

## Important function concepts

- A function declaration and a function expression are written differently and have different hoisting behavior.
- `return` sends a value back; `console.log()` only displays a value.
- A callback is a function passed to another function.
- A higher-order function takes a function as an argument or returns a function.
- A closure remembers access to variables from its outer scope.

