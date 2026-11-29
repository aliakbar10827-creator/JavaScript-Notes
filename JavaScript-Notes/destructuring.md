# Destructuring in JavaScript

**Definition:** Destructuring is syntax that extracts values from arrays or properties from objects and stores them in variables.

## 1. Array destructuring

```js
const colors = ["Red", "Green", "Blue"];
const [first, second] = colors;

console.log(first);
console.log(second);
```
**Output**
```text
Red
Green
```

## 2. Skipping array values

Use an empty space between commas to skip an element.

```js
const numbers = [10, 20, 30];
const [first, , third] = numbers;

console.log(first);
console.log(third);
```
**Output**
```text
10
30
```

## 3. Default values

A default is used when the array value or object property is `undefined`.

```js
const [name = "Guest"] = [];
console.log(name);
```
**Output**
```text
Guest
```

## 4. Object destructuring

```js
const person = {
  name: "Ali",
  age: 16
};

const { name, age } = person;

console.log(name);
console.log(age);
```
**Output**
```text
Ali
16
```

## 5. Renaming object variables

Use a colon to store a property in a variable with a different name.

```js
const person = { name: "Ali" };
const { name: studentName } = person;

console.log(studentName);
```
**Output**
```text
Ali
```

## 6. Rest in destructuring

The rest syntax collects the remaining values or properties.

```js
const [first, ...others] = [10, 20, 30, 40];
console.log(first);
console.log(others);

const user = { name: "Ali", age: 16, city: "Quetta" };
const { name, ...details } = user;
console.log(details);
```
**Output**
```text
10
[20, 30, 40]
{ age: 16, city: "Quetta" }
```

## 7. Destructuring in function parameters

```js
function showUser({ name, city }) {
  console.log(`${name} lives in ${city}`);
}

showUser({ name: "Ali", city: "Quetta" });
```
**Output**
```text
Ali lives in Quetta
```

## Important rules

- Array destructuring uses position.
- Object destructuring uses property names.
- Default values apply when the extracted value is `undefined`.
- Use `:` to rename an object property in a destructuring pattern.
- Rest syntax (`...`) collects the remaining values or properties.
