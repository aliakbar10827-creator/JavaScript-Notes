# Spread and Rest Syntax in JavaScript

**Definition:** Spread and rest syntax both use three dots (`...`), but their jobs are different.

- **Spread** expands values from an array or object.
- **Rest** collects remaining values into an array or object.

## 1. Spread with arrays

```js
const first = [1, 2];
const second = [3, 4];

const combined = [...first, ...second];

console.log(combined);
```
**Output**
```text
[1, 2, 3, 4]
```

## 2. Copying an array

```js
const fruits = ["Apple", "Mango"];
const copy = [...fruits];

copy.push("Banana");

console.log(fruits);
console.log(copy);
```
**Output**
```text
["Apple", "Mango"]
["Apple", "Mango", "Banana"]
```

Spread creates a shallow copy. Nested objects inside the array are still shared.

## 3. Spread with objects

```js
const user = { name: "Ali", age: 16 };
const updatedUser = { ...user, city: "Quetta" };

console.log(updatedUser);
```
**Output**
```text
{ name: "Ali", age: 16, city: "Quetta" }
```

If the same property is provided more than once, the later value overwrites the earlier one.

```js
const user = { name: "Ali", age: 16 };
const updated = { ...user, age: 17 };

console.log(updated.age);
```
**Output**
```text
17
```

## 4. Spread in function calls

Spread expands an array into separate function arguments.

```js
const scores = [75, 88, 92];

console.log(Math.max(...scores));
```
**Output**
```text
92
```

## 5. Rest parameters

Rest collects the remaining function arguments into one array.

```js
function addNumbers(...numbers) {
  console.log(numbers);
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(addNumbers(10, 20, 30));
```
**Output**
```text
[10, 20, 30]
60
```

## 6. Rest with other parameters

```js
function showNames(firstName, ...otherNames) {
  console.log(firstName);
  console.log(otherNames);
}

showNames("Ali", "Ahmed", "Sara", "Usman");
```
**Output**
```text
Ali
["Ahmed", "Sara", "Usman"]
```

A rest parameter must be the last parameter in a function.

## 7. Rest in destructuring

```js
const [first, ...others] = [10, 20, 30, 40];

console.log(first);
console.log(others);
```
**Output**
```text
10
[20, 30, 40]
```

## Difference

| Spread | Rest |
|---|---|
| Expands values | Collects remaining values |
| Used in array/object literals and function calls | Used in function parameters and destructuring |
| Think: open or unpack | Think: gather or collect |

**Related topic:** [Destructuring](./18-destructuring.md).
