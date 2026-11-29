# 30. Fetch API

**Short definition:** The Fetch API lets JavaScript send requests to a server and get data back, such as users, posts, or other information.

**Important information:**
- `fetch()` is used to send a request to a URL.
- It returns a Promise, so you can use `await` or `.then()`.
- Many APIs send data in JSON format.
- Always check whether the request was successful using `response.ok`.

## 30.1 Basic GET request

**Definition:** A GET request is used to get data from a server.

**Example:**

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

**Output:** An array of user objects is printed in the console. It contains information such as each user's name, email, and address. The exact data comes from the API.

**Explanation:**
- `fetch()` sends a request to the API.
- `await` waits for the response.
- `response.json()` reads the response body as JavaScript data.
- `console.log(users)` displays the received users.

## 30.2 Important steps

**Definition:** These are the main steps for getting data using Fetch.

1. **Send request:** Call `fetch()` with the API URL.
2. **Wait for response:** Use `await` to wait for the server's reply.
3. **Check response:** Use `response.ok` to check if the request was successful.
4. **Read data:** Use `response.json()` to read JSON data.
5. **Handle errors:** Use `try...catch` or `.catch()` to handle errors.

**Important information:**
- `fetch()` usually rejects for network problems, such as being offline.
- It does not automatically reject just because the server returns an HTTP error such as 404.
- Check `response.ok` to detect an unsuccessful HTTP response.

## 30.3 POST request

**Definition:** A POST request is used to send data to a server, for example, when creating a new post.

**Example:**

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

createPost().catch((error) => console.error(error));
```

**Output:** The API returns a new post object, which is printed in the console. It includes the sent title, body, and userId, and usually an id.

**Explanation:**
- `method: "POST"` tells the server that we are sending data.
- `headers` tells the server that the data is JSON.
- `JSON.stringify()` changes the JavaScript object into JSON text.
- `response.json()` reads the server's reply.

**Important information:** This example uses JSONPlaceholder, a testing API. It gives a response but does not permanently save a real post.

## 30.4 Handling network errors

**Definition:** Error handling helps you show a message when a request fails or the server returns an unsuccessful response.

**Example:**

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

**Output (when the request succeeds):** An object containing the post's information is printed in the console.

**Output (if the request fails):**

```text
Could not load data: [error message]
```

**Explanation:** The exact error message depends on the problem. The `catch` block handles errors from the request or the error thrown when `response.ok` is false.

## 30.5 Other response formats

**Definition:** The response body can be read in different ways depending on the type of data the server sends.

| Method | Use |
|---|---|
| `response.json()` | Reads JSON data |
| `response.text()` | Reads text |
| `response.blob()` | Reads files such as images |
| `response.arrayBuffer()` | Reads binary data |

**Important information:**
- Choose the method that matches the data you receive.
- A response body is normally read only once.
- These methods return Promises, so you can use `await` with them.
- This section lists methods only, so it does not produce a console output by itself.
