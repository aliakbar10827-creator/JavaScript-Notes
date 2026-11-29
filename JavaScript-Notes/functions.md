# 12. Functions in JavaScript

A function is a reusable block of code that performs a task. Functions help reduce repetition and organize programs.

## 12.1 Function declaration
Creates a named function with the `function` keyword.

```js
function greet() {
  console.log("Hello");
}

greet(); // Hello
```

## 12.2 Function expression
A function expression creates a function and assigns it to a variable.

```js
const greet = function () {
  console.log("Hello");
};

greet();
```

## 12.3 Arrow function
An arrow function uses the `=>` syntax.

```js
const add = (a, b) => {
  return a + b;
};

console.log(add(10, 5)); // 15
```

For a single expression, an arrow function can use an implicit return:

```js
const double = number => number * 2;
console.log(double(4)); // 8
```

Arrow functions do not have their own `this` or `arguments`.

## 12.4 Parameters and arguments
- Parameters are names in the function definition.
- Arguments are values supplied when the function is called.

```js
function add(a, b) { // a and b are parameters
  return a + b;
}

console.log(add(10, 20)); // 10 and 20 are arguments
```

## 12.5 `return`
Returns a value from a function and ends that function's execution.

```js
function multiply(a, b) {
  return a * b;
}

const result = multiply(5, 4);
console.log(result); // 20
```

If a function has no explicit return value, it returns `undefined`.

## 12.6 Default parameters
Provide a default value when an argument is omitted or is `undefined`.

```js
function greet(name = "Guest") {
  console.log(`Hello ${name}`);
}

greet();      // Hello Guest
greet("Ali"); // Hello Ali
```

## 12.7 Rest parameters
Collect remaining arguments into an array using `...`.

```js
function addAll(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(addAll(10, 20, 30)); // 60
```

## 12.8 Callback functions
A callback is a function passed to another function to be called by it.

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

## 12.9 Higher-order functions
A higher-order function accepts a function as an argument, returns a function, or both.

```js
function calculate(a, b, operation) {
  return operation(a, b);
}

const add = (x, y) => x + y;
console.log(calculate(10, 5, add)); // 15
```

## 12.10 IIFE
An Immediately Invoked Function Expression runs as soon as it is created.

```js
(function () {
  console.log("I run immediately");
})();
```

## 12.11 Function scope
Variables declared inside a function are local to that function.

```js
function test() {
  const name = "Ali";
  console.log(name);
}

test(); // Ali
// console.log(name); // ReferenceError
```

## 12.12 Lexical scope
An inner function can access variables from the scope in which it was defined.

```js
function outer() {
  const name = "Ali";

  function inner() {
    console.log(name);
  }

  inner();
}

outer(); // Ali
```

## 12.13 Closures

A closure is formed when a function retains access to variables from its outer lexical scope, even after that outer function has finished. Closures are useful for remembering state and creating private data.

A full explanation and examples are in [Topic 19: Closures in JavaScript](../19-closures/README.md).

## Important function concepts
- A declaration and a function expression have different hoisting behavior.
- `return` sends a value back; `console.log()` only displays a value.
- A callback is passed to another function.
- A higher-order function works with functions as values.
- Closures retain access to their lexical environment; they do not simply take a snapshot of a variable.

## Function parameters with default values

A default parameter is used when an argument is missing or is `undefined`.

```js
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

console.log(greet("Ali")); // Hello, Ali!
console.log(greet());      // Hello, Guest!
```

## Arrow functions

Arrow functions provide a shorter way to write function expressions. If the body contains one expression, its value is returned automatically.

```js
const square = number => number * number;
console.log(square(5)); // 25

const add = (a, b) => {
  return a + b;
};
console.log(add(3, 4)); // 7
```

Arrow functions do not have their own `this` or `arguments`, so they are not interchangeable with regular functions in every situation.

## Callback functions

A callback is a function passed to another function to be called later.

```js
function processUser(name, callback) {
  callback(name);
}

processUser("Ali", function (userName) {
  console.log(`Welcome, ${userName}`);
});
```
