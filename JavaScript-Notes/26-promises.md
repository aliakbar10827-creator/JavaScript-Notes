# Promises in JavaScript

**Definition:** A Promise is an object that represents the eventual success or failure of an asynchronous operation. It lets code handle a result that may become available later.

## 1. Promise states

A Promise has three states:

| State | Meaning |
|---|---|
| Pending | The operation has not finished yet |
| Fulfilled | The operation completed successfully |
| Rejected | The operation failed |

A Promise starts pending and eventually becomes fulfilled or rejected. Once settled, its state does not change.

## 2. Creating a Promise

The `Promise` constructor receives an executor function with two common parameters:

- `resolve(value)` fulfills the Promise with a value.
- `reject(reason)` rejects the Promise with a reason.

```js
const task = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Task completed");
  } else {
    reject(new Error("Task failed"));
  }
});
```
**Output:** No console output yet. This code creates the Promise.

## 3. then()

`then()` attaches a handler that runs when the Promise is fulfilled. It returns a new Promise, which allows chaining.

```js
task.then(result => {
  console.log(result);
});
```
**Output**
```text
Task completed
```

## 4. catch()

`catch()` handles a rejection in the Promise chain.

```js
const failedTask = new Promise((resolve, reject) => {
  reject(new Error("Task failed"));
});

failedTask.catch(error => {
  console.log(error.message);
});
```
**Output**
```text
Task failed
```

## 5. finally()

`finally()` runs when a Promise settles, whether it fulfills or rejects. It does not receive the fulfillment value or rejection reason as an argument.

```js
Promise.resolve("Done")
  .finally(() => {
    console.log("Operation finished");
  });
```
**Output**
```text
Operation finished
```

## 6. Promise chaining

The value returned by one `then()` handler becomes the fulfillment value for the next handler. Returning a Promise makes the chain wait for it.

```js
Promise.resolve(5)
  .then(number => number * 2)
  .then(result => {
    console.log(result);
  });
```
**Output**
```text
10
```

## 7. Useful Promise methods

| Method | Meaning |
|---|---|
| `Promise.all()` | Fulfills when all inputs fulfill; rejects as soon as an input rejects |
| `Promise.allSettled()` | Waits until every input settles and reports each result |
| `Promise.race()` | Settles with the first input that settles |
| `Promise.any()` | Fulfills with the first fulfilled input; rejects if all inputs reject |

**Example: Promise.all()**
```js
Promise.all([
  Promise.resolve("Apple"),
  Promise.resolve("Mango")
]).then(results => {
  console.log(results);
});
```
**Output**
```text
["Apple", "Mango"]
```

## 8. async and await

- An `async` function always returns a Promise.
- `await` pauses that async function until the Promise settles. If fulfilled, it gives the fulfillment value; if rejected, it throws the rejection reason.

```js
async function getMessage() {
  return "Hello Ali";
}

getMessage().then(message => console.log(message));
```
**Output**
```text
Hello Ali
```

See [Async and Await](./27-async-await.md) for more examples.

## 9. Error handling

Use `catch()` or `try...catch` to handle rejections. A rejected Promise that is not handled can cause an unhandled rejection warning or error.

```js
async function runTask() {
  try {
    const result = await Promise.reject(new Error("Something went wrong"));
    console.log(result);
  } catch (error) {
    console.log(error.message);
  }
}

runTask();
```
**Output**
```text
Something went wrong
```

## Important rules

- A Promise represents a future result.
- The states are pending, fulfilled, and rejected.
- `resolve()` fulfills; `reject()` rejects.
- `then()` handles fulfillment, `catch()` handles rejection, and `finally()` runs after settlement.
- Promise handlers run asynchronously as microtasks.
- Handle rejections to avoid unhandled Promise errors.
