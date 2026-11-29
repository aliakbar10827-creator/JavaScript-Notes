# 19. Closures in JavaScript

**Definition:** A closure is created when an inner function remembers and can access variables from its outer function's scope, even after the outer function has finished running.

**Important information:**
- A closure is formed when a function is created inside another function and uses variables from the outer scope.
- The inner function keeps access to those outer variables.
- The outer function does not need to be running for the inner function to use the remembered variables.
- Closures are commonly used to remember data and create private variables.

## 19.1 Basic example

**Explanation:** The `inner()` function uses the `message` variable from the `outer()` function. Even after `outer()` finishes, the returned `inner()` function can still access `message`.

**Example:**

```js
function outer() {
  const message = "Hello from outer";

  function inner() {
    console.log(message);
  }

  return inner;
}

const myFunction = outer();
myFunction();
```

**Output:**

```text
Hello from outer
```

## 19.2 Closure for a counter

**Definition:** A counter closure remembers the value of a variable between function calls. Each time the returned function runs, it can update and use the same `count` variable.

**Example:**

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter());
console.log(counter());
console.log(counter());
```

**Output:**

```text
1
2
3
```

**Explanation of output:**
- First call: `count` changes from 0 to 1.
- Second call: `count` changes from 1 to 2.
- Third call: `count` changes from 2 to 3.
- The value is remembered because the returned function forms a closure.

## 19.3 Why closures are useful

**Definition:** Closures are useful because they allow functions to remember and use variables from their outer scope.

**Common uses:**
- **Remembering state:** Keeping a value between function calls, such as a counter.
- **Private variables:** Preventing outside code from directly changing certain variables.
- **Function factories:** Creating functions with different remembered values.
- **Callbacks and event handlers:** Remembering information that a function needs when it runs later.

**Example (function factory):**

```js
function multiplyBy(number) {
  return function (value) {
    return value * number;
  };
}

const double = multiplyBy(2);
const triple = multiplyBy(3);

console.log(double(5));
console.log(triple(5));
```

**Output:**

```text
10
15
```

**Explanation:** The `double` function remembers `number = 2`, while the `triple` function remembers `number = 3`.

## 19.4 Important point: Closures remember variables

A closure retains access to its lexical environment. It does not simply make a snapshot of a variable's value. If the remembered variable changes, the closure can access its updated value.

**Example:**

```js
function outer() {
  let message = "Hello";

  return function () {
    console.log(message);
  };
}

const showMessage = outer();
showMessage();
```

**Output:**

```text
Hello
```

**Important rule:** The inner function can still access `message` after `outer()` has finished because of the closure.

## 19.5 Practical use: Remembering state

Closures let a function remember variables from the scope where it was created, even after the outer function has finished.

**Example:**

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter());
console.log(counter());
console.log(counter());
```

**Output:**

```text
1
2
3
```

Each call to `createCounter()` creates a separate closure with its own `count` variable.

## 19.6 Closures and private data

**Definition:** A closure can keep a variable private inside an outer function. Outside code cannot access that variable directly, but it can use functions returned by the outer function to work with it.

**Example:**

```js
function createBankAccount() {
  let balance = 0;

  return {
    deposit(amount) {
      balance += amount;
      return balance;
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount();

console.log(account.deposit(100));
console.log(account.getBalance());
```

**Output:**

```text
100
100
```

**Explanation of output:**
- `deposit(100)` adds 100 to the private `balance) and returns the new balance.
- `getBalance()` returns the current balance.
- The `balance` variable cannot be accessed directly from outside the closure.

**Important information:**
- The `balance` variable is private to the outer function's scope.
- The returned methods can access and update it.
- This is one way closures help protect data from direct outside access.
