# 28. Promises in JavaScript

A Promise is an object that represents the result of an asynchronous task. It may complete successfully or fail later.

For example, when JavaScript requests data from a server, a Promise helps handle the result when it arrives.

## 28.1 Promise States

A Promise has three states:

| State | Meaning |
|---|---|
| Pending | The task is still running or waiting. |
| Fulfilled | The task completed successfully. |
| Rejected | The task failed. |

A Promise starts as pending and later becomes fulfilled or rejected.

## 28.2 Creating a Promise

Use the `new Promise()` constructor to create a Promise. It receives a function with two parameters:

- `resolve()`: marks the Promise as fulfilled.
- `reject()`: marks the Promise as rejected.

**Example:**

```js
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Task completed");
    } else {
        reject("Task failed");
    }
});
```

This example only creates the Promise. It does not display an output by itself.

## 28.3 `.then()` Method

The `.then()` method runs when a Promise is fulfilled. It receives the fulfilled value.

**Example:**

```js
myPromise.then((result) => {
    console.log(result);
});
```

**Output:**
```
Task completed
```

## 28.4 `.catch()` Method

The `.catch()` method handles a rejected Promise. It receives the rejection reason.

**Example:**

```js
const failedPromise = new Promise((resolve, reject) => {
    reject("Task failed");
});

failedPromise.catch((error) => {
    console.log(error);
});
```

**Output:**
```
Task failed
```

## 28.5 `.finally()` Method

The `.finally()` method runs when a Promise is settled, whether it is fulfilled or rejected. It does not receive the result or rejection reason as an argument.

**Example:**

```js
Promise.resolve("Done")
    .finally(() => {
        console.log("Operation finished");
    });
```

**Output:**
```
Operation finished
```

## 28.6 Promise Chaining

Promise chaining means using multiple `.then()` methods one after another. The value returned by one `.then()` is passed to the next one.

**Example:**

```js
Promise.resolve(5)
    .then((number) => {
        return number * 2;
    })
    .then((result) => {
        console.log(result);
    });
```

**Output:**
```
10
```

## 28.7 Useful Promise Methods

| Method | Meaning |
|---|---|
| `Promise.all()` | Waits for all Promises to fulfill. Rejects if any input Promise rejects. |
| `Promise.allSettled()` | Waits until all Promises are settled, whether fulfilled or rejected. |
| `Promise.race()` | Settles with the first input Promise that settles. |
| `Promise.any()` | Fulfills with the first fulfilled Promise. Rejects if all input Promises reject. |

**Example using `Promise.all()`:**

```js
Promise.all([
    Promise.resolve("Apple"),
    Promise.resolve("Mango")
]).then((results) => {
    console.log(results);
});
```

**Output:**
```
["Apple", "Mango"]
```

## 28.8 `async` and `await`

- `async` makes a function return a Promise.
- `await` waits for a Promise to settle inside an async function and gives its fulfilled value. If it rejects, `await` throws the rejection reason.

**Example:**

```js
async function getMessage() {
    return "Hello Ali";
}

getMessage().then((message) => {
    console.log(message);
});
```

**Output:**
```
Hello Ali
```

## 28.9 Handling Errors with `try...catch`

Use `try...catch` with `async` and `await` to handle rejected Promises.

**Example:**

```js
async function runTask() {
    try {
        const result = await Promise.reject(
            new Error("Something went wrong")
        );

        console.log(result);
    } catch (error) {
        console.log(error.message);
    }
}

runTask();
```

**Output:**
```
Something went wrong
```

## Important Points

- A Promise represents the future result of an asynchronous task.
- The three states are pending, fulfilled, and rejected.
- `resolve()` fulfills a Promise; `reject()` rejects it.
- `.then()` handles fulfillment.
- `.catch()` handles rejection.
- `.finally()` runs after the Promise settles.
- `async` functions always return Promises.
- Use `await` and `try...catch` to write and handle asynchronous code clearly.
- Always handle rejected Promises to avoid unhandled rejection errors.
