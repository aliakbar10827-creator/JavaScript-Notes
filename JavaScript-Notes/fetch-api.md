# 30. Fetch API

The Fetch API makes HTTP requests, commonly to retrieve data from a server. It is available in modern browsers and many modern JavaScript runtimes.

## 30.1 Basic GET request

```js
async function getUsers() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const users = await response.json();
  console.log(users);
}

getUsers().catch((error) => console.error(error));
```

## 30.2 Important steps

1. Call `fetch()` with a URL.
2. Await the response.
3. Check `response.ok` or the status code.
4. Read the body, for example with `response.json()`.
5. Handle errors.

`fetch()` generally rejects for network-level failures, not simply because the server returned an HTTP error such as 404. Check `response.ok`.

## 30.3 POST request

```js
async function createPost() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      title: "Hello",
      body: "Learning Fetch",
      userId: 1
    })
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const data = await response.json();
  console.log(data);
}
```

Real APIs may require authentication and may have different permissions or request formats.

## 30.4 Handling network errors

Use `try...catch` for network failures, and check `response.ok` for HTTP error responses.

```js
async function loadData() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    const post = await response.json();
    console.log(post);
  } catch (error) {
    console.error("Could not load data:", error.message);
  }
}

loadData();
```

## 30.5 Other response formats

Depending on the server response, you can use `response.text()`, `response.blob()`, or `response.arrayBuffer()`. A response body is generally read once, so choose the method that matches the data you need.
