# Fetch API in JavaScript

**Definition:** The Fetch API lets JavaScript send HTTP requests to a server and read the response. It is commonly used to get or send data to a web API.

## 1. Basic GET request

A GET request asks a server to return data.

```js
async function getPost() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const post = await response.json();
  console.log(post);
}

getPost().catch(error => console.error(error.message));
```
**Output:** An object for post 1 is printed. It contains properties such as `userId`, `id`, `title`, and `body`. The values come from the API.

## 2. Main steps

1. Call `fetch(url)` to send the request.
2. Wait for the response (for example, with `await`).
3. Check `response.ok` to see whether the HTTP status is successful.
4. Read the response body using a method such as `response.json()`.
5. Handle errors using `try...catch` or `.catch()`.

**Important:** `fetch()` usually rejects for network errors, but it does not automatically reject for HTTP errors such as 404 or 500. Check `response.ok`.

## 3. POST request

A POST request sends data to a server, often to create a resource.

```js
async function createPost() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      title: "Hello",
      body: "I am learning Fetch",
      userId: 1
    })
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const data = await response.json();
  console.log(data);
}

createPost().catch(error => console.error(error.message));
```
**Output:** JSONPlaceholder returns an object containing the submitted fields and a generated `id`.

**Explanation**
- `method` selects the HTTP method.
- `headers` describes the request body format.
- `JSON.stringify()` converts a JavaScript object into JSON text.
- `response.json()` reads JSON from the response.

**Note:** JSONPlaceholder is a testing API. Its POST response is simulated; it does not permanently save a real post.

## 4. Handling errors with try...catch

```js
async function loadData() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    const post = await response.json();
    console.log(post.title);
  } catch (error) {
    console.error("Could not load data:", error.message);
  }
}

loadData();
```
**Output when successful:** The title of post 1 is printed.

**Output if an error occurs:** A message beginning with `Could not load data:` is printed. The exact error depends on the failure.

## 5. Other response body methods

| Method | Purpose |
|---|---|
| `response.json()` | Read JSON and parse it into JavaScript data |
| `response.text()` | Read text |
| `response.blob()` | Read binary data as a Blob, often useful for files/images |
| `response.arrayBuffer()` | Read binary data as an ArrayBuffer |

The response body is normally consumed once. Choose the method that matches the response format.

## 6. Common HTTP methods

| Method | Common purpose |
|---|---|
| GET | Read data |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

## Important rules

- `fetch()` returns a Promise.
- `response.json()` also returns a Promise.
- Check `response.ok`; a 404 response does not automatically enter `catch`.
- Use `JSON.stringify()` when sending a JavaScript object as a JSON request body.
- Real APIs may require authentication, permissions, or specific request fields.
