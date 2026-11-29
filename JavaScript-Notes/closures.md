# 19. Closures in JavaScript

A closure is created when a function remembers and can access variables from its outer lexical scope, even after the outer function has finished running.

## 19.1 Basic example

```js
function outer() {
  const message = "Hello from outer";

  function inner() {
    console.log(message);
  }

  return inner;
}

const myFunction = outer();
myFunction(); // Hello from outer
```

The inner function still has access to `message`.

## 19.2 Closure for a counter

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

## 19.3 Why closures are useful

- Remembering state between function calls.
- Creating private variables.
- Building function factories.
- Handling callbacks and event handlers.

## 19.4 Important point

A closure retains access to its lexical environment. It does not simply make a snapshot of the variable's value.
