# JSON in JavaScript

**Definition:** JSON means JavaScript Object Notation. It is a text format used to store and exchange data between applications, especially between a browser and a server.

JSON looks similar to JavaScript object syntax, but JSON is text and follows stricter rules.

## 1. JSON.stringify()

**Definition:** `JSON.stringify()` converts a JavaScript value into a JSON string.

```js
const user = {
  name: "Ali",
  age: 16
};

const jsonText = JSON.stringify(user);

console.log(jsonText);
console.log(typeof jsonText);
```
**Output**
```text
{"name":"Ali","age":16}
string
```

## 2. JSON.parse()

**Definition:** `JSON.parse()` converts valid JSON text into a JavaScript value.

```js
const jsonText = '{"name":"Ali","age":16}';
const user = JSON.parse(jsonText);

console.log(user.name);
console.log(user.age);
console.log(typeof user);
```
**Output**
```text
Ali
16
object
```

## 3. JSON rules

- Property names and string values must use double quotes.
- JSON supports strings, numbers, booleans, null, arrays, and objects.
- JSON does not support functions, comments, or `undefined`.
- A trailing comma is not allowed.
- JSON is text, not a JavaScript object.

## 4. Example with an array

```js
const fruits = ["Apple", "Mango"];
const text = JSON.stringify(fruits);
const result = JSON.parse(text);

console.log(text);
console.log(result[0]);
```
**Output**
```text
["Apple","Mango"]
Apple
```

## Important rules

- Use `JSON.stringify()` to convert JavaScript data to JSON text.
- Use `JSON.parse()` to convert JSON text into JavaScript data.
- Invalid JSON causes `JSON.parse()` to throw a `SyntaxError`.
- Fetch API responses are often JSON; see [Fetch API](./28-fetch-api.md).
