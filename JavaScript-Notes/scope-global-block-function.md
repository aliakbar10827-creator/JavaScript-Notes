# Scope in JavaScript

**Definition:** Scope determines where a variable or function can be accessed in a program.

JavaScript commonly uses global scope, function scope, and block scope.

## 1. Global scope

A variable declared outside a function or block is in the surrounding global scope. Its exact availability depends on whether the code runs as a classic script, module, or in another environment.

```js
const siteName = "My Website";

function showSite() {
  console.log(siteName);
}

showSite();
console.log(siteName);
```
**Output**
```text
My Website
My Website
```

## 2. Function scope

A variable declared inside a function is available inside that function, not outside it.

```js
function greet() {
  const message = "Hello";
  console.log(message);
}

greet();
// console.log(message); // ReferenceError
```
**Output**
```text
Hello
```

## 3. Block scope

A block is code inside curly braces `{}`, such as the body of an `if` statement or loop. Variables declared with `let` and `const` are limited to that block.

```js
if (true) {
  let city = "Quetta";
  const country = "Pakistan";
  console.log(city, country);
}

// console.log(city); // ReferenceError
```
**Output**
```text
Quetta Pakistan
```

## 4. var vs let and const

`var` is function-scoped (or global-scoped when declared outside a function); it is not block-scoped. `let` and `const` are block-scoped.

```js
if (true) {
  var score = 100;
  let level = 2;
  console.log(score, level);
}

console.log(score);
// console.log(level); // ReferenceError
```
**Output**
```text
100 2
100
```

## 5. Lexical scope

Lexical scope means that a function's access to outer variables is determined by where the function is written in the code.

```js
function outer() {
  const message = "From outer";

  function inner() {
    console.log(message);
  }

  inner();
}

outer();
```
**Output**
```text
From outer
```

## 6. Scope chain

When JavaScript looks for a variable, it checks the current scope first, then each outer scope until it finds the variable or reaches the outermost scope.

```js
const color = "blue";

function outer() {
  const size = "large";

  function inner() {
    const shape = "circle";
    console.log(color, size, shape);
  }

  inner();
}

outer();
```
**Output**
```text
blue large circle
```

## Comparison

| Declaration | Scope type |
|---|---|
| `var` | Function scope, or global scope when declared outside a function |
| `let` | Block scope |
| `const` | Block scope |

A function body is also a block. Therefore, a `let` or `const` declared directly inside a function is accessible within that function body, but its scope type is still block scope.

## Important rules

- Inner scopes can access variables from outer scopes.
- Outer scopes cannot access variables declared only inside inner scopes.
- `var` ignores ordinary block boundaries, but not function boundaries.
- `let` and `const` are block-scoped.
- Keep variables in the smallest scope that needs them to avoid naming conflicts.
