# 28. Promises in JavaScript

A Promise represents the eventual success or failure of an asynchronous operation.

## 28.1 Promise states

A Promise has three states:

- Pending: still waiting.
- Fulfilled: completed successfully.
- Rejected: completed with an error or reason.

## 28.2 Creating a Promise

```js
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Task completed");
  } else {
    reject(new Error("Task failed"));
  }
});
```

## 28.3 `.then()`

Runs when a Promise is fulfilled.

```js
myPromise.then((result) => {
  console.log(result);
});
```

## 28.4 `.catch()`

Handles rejection.

```js
myPromise.catch((error) => {
  console.log(error.message);
});
```

## 28.5 `.finally()`

Runs after the Promise settles, whether fulfilled or rejected.

```js
myPromise.finally(() => {
  console.log("Operation finished");
});
```

## 28.6 Promise chaining

```js
Promise.resolve(5)
  .then((number) => number * 2)
  .then((result) => console.log(result)); // 10
```

## 28.7 Useful Promise methods

- `Promise.all()`: fulfills when all fulfill; rejects when one rejects.
- `Promise.allSettled()`: waits for all to settle.
- `Promise.race()`: settles with the first settled input.
- `Promise.any()`: fulfills with the first fulfilled input, or rejects if all reject.

## 28.8 Using `async` and `await`

An `async` function always returns a Promise. `await` pauses that async function until the Promise settles, then gives the fulfilled value or throws the rejection reason.

```js
async function getMessage() {
  return "Hello";
}

getMessage().then(message => console.log(message)); // Hello
```

## 28.9 Handling rejected promises

Use `try...catch` inside an async function to handle a rejected Promise.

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

Remember to handle rejected promises so failures do not become unhandled rejections.
