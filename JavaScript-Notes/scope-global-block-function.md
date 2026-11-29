# 2. Scope in JavaScript

Scope determines where a variable can be accessed in a program.

## 2.1 Global scope
A variable declared outside functions and blocks is generally available throughout its script (subject to module and environment rules).

```js
const siteName = "My Website";

function showSite() {
  console.log(siteName);
}

showSite(); // My Website
console.log(siteName); // My Website
```

## 2.2 Function scope
Variables declared with `var`, `let`, or `const` inside a function are local to that function and cannot normally be accessed outside it.

```js
function greet() {
  let message = "Hello";
  console.log(message);
}

greet(); // Hello
// console.log(message); // ReferenceError
```

## 2.3 Block scope
A block is code inside `{ }`, such as an `if` statement or loop. `let` and `const` are limited to the block in which they are declared.

```js
if (true) {
  let city = "Quetta";
  const country = "Pakistan";
  console.log(city, country);
}

// console.log(city); // ReferenceError
```

`var` is not block-scoped:

```js
if (true) {
  var score = 100;
}

console.log(score); // 100
```

## 2.4 Scope comparison

| Declaration | Block-scoped | Function-scoped |
|---|---:|---:|
| `var` | No | Yes |
| `let` | Yes | Yes (also limited by block) |
| `const` | Yes | Yes (also limited by block) |

## 2.5 Lexical scope
An inner function can access variables in its outer function because scope is determined by where functions are written.

```js
function outer() {
  const message = "From outer";

  function inner() {
    console.log(message);
  }

  inner();
}

outer(); // From outer
```

## Important
An inner scope can usually read variables from its outer scope, but an outer scope cannot access variables declared only inside an inner scope.
