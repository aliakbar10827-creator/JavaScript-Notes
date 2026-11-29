# 19. Closures in JavaScript

**Short definition:** A closure is a function that remembers variables from the function around it, even after that outer function has finished.

**Important points:**
- A closure is made when an inner function uses a variable from an outer function.
- The inner function can keep using that variable later.
- Closures help functions remember values and keep some data private.

## 19.1 Basic example

**Short definition:** The inner function remembers the variable `message` from the outer function.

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

**Explanation:** Even after `outer()` finishes, `myFunction()` can still use the `message` variable.

## 19.2 Closure for a counter

**Short definition:** A counter closure remembers the count each time the function runs.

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

**Explanation:**
- First call: `count` becomes 1.
- Second call: `count` becomes 2.
- Third call: `count` becomes 3.
- The function remembers the same `count` variable between calls.

## 19.3 Why closures are useful

**Short definition:** Closures help a function remember and use values from another function.

**Common uses:**
- **Remembering values:** Keeping a counter's value between calls.
- **Private data:** Keeping a variable from being changed directly outside a function.
- **Making functions:** Creating new functions that remember different values.
- **Callbacks:** Keeping needed information for a function that runs later.

**Example (making functions):**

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

**Explanation:** `double` remembers 2, and `triple` remembers 3.

## 19.4 Important point: Closures remember variables

**Short definition:** A closure remembers access to a variable, not just its value at one moment.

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

**Important rule:** The inner function can still use `message` after the outer function has finished.

## 19.5 Practical use: Remembering values

**Short definition:** Closures can keep a value safe and remember it between function calls.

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

Each time you call `createCounter()`, it makes a new counter with its own `count` variable.

## 19.6 Closures and private data

**Short definition:** A closure can keep a variable private so outside code cannot use it directly.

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

**Explanation:**
- `deposit(100)` adds 100 to the balance and returns it.
- `getBalance()` shows the current balance.
- Outside code cannot access the `balance` variable directly.

**Important points:**
- `balance` stays inside the outer function.
- The returned methods can use and change it.
- This is one way closures help keep data private.
