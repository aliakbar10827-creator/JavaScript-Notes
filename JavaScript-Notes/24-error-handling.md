# Error Handling in JavaScript

**Definition:** Error handling is the process of detecting and responding to problems so a program can fail in a controlled way.

## 1. Common types of errors

| Error | Meaning |
|---|---|
| SyntaxError | Code does not follow JavaScript syntax rules |
| ReferenceError | Code uses a variable that cannot be found or accessed |
| TypeError | An operation is used with an unsuitable value |
| RangeError | A value is outside an allowed range |

## 2. try...catch

- `try` contains code that may cause an error.
- `catch` runs if an error is thrown in the try block.

```js
try {
  console.log(userName);
} catch (error) {
  console.log("An error occurred");
}
```
**Output**
```text
An error occurred
```

## 3. The error object

The catch variable can provide information about the error, including its message.

```js
try {
  throw new Error("Something went wrong");
} catch (error) {
  console.log(error.name);
  console.log(error.message);
}
```
**Output**
```text
Error
Something went wrong
```

## 4. throw

The `throw` statement creates an error or throws another value. It immediately stops the current block and looks for a matching error handler.

```js
function checkAge(age) {
  if (age < 0) {
    throw new Error("Age cannot be negative");
  }

  return "Age accepted";
}

try {
  console.log(checkAge(-2));
} catch (error) {
  console.log(error.message);
}
```
**Output**
```text
Age cannot be negative
```

## 5. finally

The `finally` block runs after try/catch whether an error occurred or not (unless execution is interrupted in an unusual way).

```js
try {
  console.log("Try block");
} catch (error) {
  console.log("Catch block");
} finally {
  console.log("Finally block");
}
```
**Output**
```text
Try block
Finally block
```

## 6. Handling Promise errors

Use `.catch()` or `try...catch` with `await` to handle rejected Promises.

```js
async function getData() {
  try {
    await Promise.reject(new Error("Request failed"));
  } catch (error) {
    console.log(error.message);
  }
}

getData();
```
**Output**
```text
Request failed
```

## Important rules

- Use `try...catch` around code that may throw and that you can handle.
- Use `throw new Error("message")` to report a meaningful problem.
- Do not silently ignore errors.
- Validate user input before using it.
- `finally` is useful for cleanup that should happen whether an operation succeeds or fails.
