# 6. Understanding `var` and `let` in Scope

The main difference between `var` and `let` is how they behave inside blocks.

## 6.1 `var` ignores block scope

```js
if (true) {
  var message = "Hello";
}

console.log(message); // Hello
```

The `var` variable belongs to the surrounding function scope, or global scope if it is not inside a function.

## 6.2 `let` follows block scope

```js
if (true) {
  let message = "Hello";
  console.log(message); // Hello
}

// console.log(message); // ReferenceError
```

The `let` variable is available only inside the block.

## 6.3 Inside a function

```js
function test() {
  if (true) {
    var a = 10;
    let b = 20;
  }

  console.log(a); // 10
  // console.log(b); // ReferenceError
}

test();
```

`var` is function-scoped; `let` is block-scoped.

## 6.4 Loop example
`let` creates a separate loop binding for each iteration, which is useful for callbacks.

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Logs 0, 1, 2
```

With `var`, there is one function/global-scoped `i`, so callbacks run after the loop and commonly log `3`, `3`, `3`.

## Rule to remember
Use `let` or `const` for predictable block scope. Avoid `var` in new code unless its function-scoped behavior is intentional.

## More about block scope

A block is commonly the code between a pair of curly braces. Variables declared with `let` and `const` are available only inside the block where they are declared.

```js
if (true) {
  let score = 90;
  const grade = "A";
  console.log(score, grade);
}

// console.log(score); // ReferenceError
// console.log(grade); // ReferenceError
```

A `var` declaration is not block-scoped. It is scoped to the nearest function, or to the global scope when declared outside a function.

```js
if (true) {
  var status = "Ready";
}

console.log(status); // "Ready"
```

For predictable modern code, prefer `let` and `const` over `var`.