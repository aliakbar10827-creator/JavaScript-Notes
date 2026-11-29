# Closures in JavaScript

**Definition:** A closure is created when a function remembers and can continue to access variables from the scope in which it was created, even after that outer function has finished.

## 1. Basic closure

```js
function outer() {
  const message = "Hello from outer";

  function inner() {
    console.log(message);
  }

  return inner;
}

const showMessage = outer();
showMessage();
```
**Output**
```text
Hello from outer
```

**Explanation:** `outer()` returns the inner function. The returned function still remembers the `message` variable.

## 2. Closure counter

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
**Output**
```text
1
2
3
```

Each call to `counter()` uses the same remembered `count` variable.

## 3. Separate closures keep separate values

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const firstCounter = createCounter();
const secondCounter = createCounter();

console.log(firstCounter());
console.log(firstCounter());
console.log(secondCounter());
```
**Output**
```text
1
2
1
```

Each call to `createCounter()` creates a new function with its own separate `count`.

## 4. Function factory

A closure can create functions that remember different values.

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
**Output**
```text
10
15
```

## 5. Keeping data private

A closure can let outside code use a value through selected methods without giving direct access to the variable.

```js
function createAccount() {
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

const account = createAccount();

console.log(account.deposit(100));
console.log(account.getBalance());
console.log(account.balance);
```
**Output**
```text
100
100
undefined
```

The `balance` variable is not a public property of `account`. The returned methods can still access it through their closure.

## 6. Where closures are useful

- **Counters:** Remember a number between function calls.
- **Private data:** Control how a value is read or changed.
- **Function factories:** Create functions that remember different settings.
- **Callbacks:** Keep access to values needed by code that runs later.

## Important rules

- A closure remembers access to variables, not just a frozen copy of their values.
- Each function call can create a separate closure with separate variables.
- Closures are created naturally in JavaScript; you do not need a special keyword.
- A closure can keep variables in memory while the function can still access them.
