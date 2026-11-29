# Async and Await in JavaScript

**Definition:** `async` and `await` are syntax for working with Promises. They make asynchronous code easier to read.

## 1. async function

An `async` function always returns a Promise. If you return a normal value, the Promise fulfills with that value.

```js
async function greet() {
  return "Hello Ali";
}

greet().then(message => console.log(message));
```
**Output**
```text
Hello Ali
```

## 2. await

`await` waits for a Promise to settle inside an async function. If it fulfills, `await` gives its value.

```js
function getNumber() {
  return Promise.resolve(10);
}

async function showNumber() {
  const number = await getNumber();
  console.log(number);
}

showNumber();
```
**Output**
```text
10
```

## 3. Using await with fetch

```js
async function getPost() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const post = await response.json();
  console.log(post.title);
}

getPost().catch(error => console.error(error.message));
```
**Output:** The title of post 1 is printed after the API responds. The exact title comes from the API.

## 4. Error handling with try...catch

If an awaited Promise rejects, `await` throws the rejection reason. Use `try...catch` to handle it.

```js
async function loadUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    if (!response.ok) {
      throw new Error("Could not load user");
    }

    const user = await response.json();
    console.log(user.name);
  } catch (error) {
    console.log("Error:", error.message);
  }
}

loadUser();
```
**Output when successful:** The user's name is printed. If a request or parsing error occurs, the catch block prints an error message.

## 5. Running tasks in parallel with Promise.all()

If tasks do not depend on one another, `Promise.all()` can wait for them together.

```js
async function showResults() {
  const [first, second] = await Promise.all([
    Promise.resolve("First"),
    Promise.resolve("Second")
  ]);

  console.log(first);
  console.log(second);
}

showResults();
```
**Output**
```text
First
Second
```

## Important rules

- An `async` function always returns a Promise.
- `await` can be used inside async functions; modern JavaScript also supports top-level await in modules.
- `await` pauses the async function, not the entire JavaScript program.
- Use `try...catch` for errors from awaited Promises.
- Use `Promise.all()` when independent tasks can run at the same time.
- See [Promises](./26-promises.md) for Promise states and methods.
