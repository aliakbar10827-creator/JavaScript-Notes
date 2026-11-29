# Functions in JavaScript

**Definition:** A function is a reusable block of code designed to perform a particular task. It runs when it is called.

**Why functions are useful**
- They prevent repeated code.
- They divide a large program into smaller tasks.
- They can accept input and return a result.

## 1. Function declaration

A function declaration creates a named function using the `function` keyword.

**Syntax**
```js
function functionName(parameters) {
  // code
}
functionName(arguments);
```

**Example**
```js
function greet() {
  console.log("Hello!");
}

greet();
```
**Output**
```text
Hello!
```

Function declarations are hoisted and can generally be called before their declaration in the same scope.

## 2. Function expression

A function expression creates a function and stores it in a variable.

```js
const greet = function () {
  console.log("Hello!");
};

greet();
```
**Output**
```text
Hello!
```

A function expression stored in a `const` or `let` variable cannot be called before that variable is initialized.

## 3. Arrow function

An arrow function is a shorter way to write a function. It uses the `=>` symbol.

```js
const add = (a, b) => {
  return a + b;
};

console.log(add(10, 5));
```
**Output**
```text
15
```

For a single expression, an arrow function can use an implicit return:

```js
const double = number => number * 2;
console.log(double(4));
```
**Output**
```text
8
```

**Important:** Arrow functions do not have their own `this` or `arguments`. They use `this` from their surrounding scope.

## 4. Parameters and arguments

- **Parameters** are variable names written in the function definition.
- **Arguments** are the actual values passed when calling the function.

```js
function add(a, b) { // a and b are parameters
  return a + b;
}

console.log(add(10, 20)); // 10 and 20 are arguments
```
**Output**
```text
30
```

## 5. return vs console.log()

- `return` sends a value back to the code that called the function and ends that function call.
- `console.log()` displays a value in the console; it does not return that value from your function.

```js
function multiply(a, b) {
  return a * b;
}

const result = multiply(5, 4);
console.log(result);
```
**Output**
```text
20
```

If a function reaches its end without a `return`, it returns `undefined`.

```js
function sayHi() {
  console.log("Hi");
}

console.log(sayHi());
```
**Output**
```text
Hi
undefined
```

## 6. Default parameters

A default parameter supplies a value when an argument is missing or is `undefined`.

```js
function greet(name = "Guest") {
  console.log(`Hello, ${name}`);
}

greet();
greet("Ali");
```
**Output**
```text
Hello, Guest
Hello, Ali
```

## 7. Rest parameters

A rest parameter collects the remaining arguments into an array. It uses three dots and must be the last parameter.

```js
function addAll(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(addAll(10, 20, 30));
```
**Output**
```text
60
```

## 8. Callback function

A callback is a function passed to another function so that it can be called later or at a chosen time.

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
**Output**
```text
Hello
Welcome
```

## 9. Higher-order function

A higher-order function takes another function as an argument, returns a function, or does both.

```js
function calculate(a, b, operation) {
  return operation(a, b);
}

const addNumbers = (x, y) => x + y;
console.log(calculate(10, 5, addNumbers));
```
**Output**
```text
15
```

## 10. IIFE

IIFE means Immediately Invoked Function Expression. It is a function expression that is called immediately after it is created.

```js
(function () {
  console.log("I run immediately");
})();
```
**Output**
```text
I run immediately
```

## 11. Function scope and lexical scope

Variables declared inside a function are local to that function. An inner function can access variables from the outer scope in which it was written.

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
**Output**
```text
Ali
```

## 12. Closures

A closure happens when an inner function remembers access to variables from its outer function, even after the outer function has finished.

See [Closures in JavaScript](./21-closures.md) for counters, private data, and more examples.

## Important rules

- A function runs when it is called.
- Parameters are placeholders; arguments are supplied values.
- Use `return` when the calling code needs a result.
- Function declarations and function expressions have different hoisting behavior.
- A callback is a function passed to another function.
- Arrow functions do not create their own `this`.
