# Arrays in JavaScript

**Definition:** An array is an ordered collection that stores multiple values in one variable. Arrays use square brackets `[]` and zero-based indexes.

## 1. Creating arrays

**Syntax**
```js
const arrayName = [value1, value2, value3];
```

```js
const fruits = ["Apple", "Mango", "Banana"];
const numbers = [10, 20, 30];
const empty = [];

console.log(fruits);
console.log(numbers);
console.log(empty);
```
**Output**
```text
["Apple", "Mango", "Banana"]
[10, 20, 30]
[]
```

An array can contain different data types, although arrays of one consistent type are often easier to work with.

## 2. Accessing elements and length

Array indexes start at `0`. The `length` property gives the number of elements.

```js
const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]);
console.log(fruits[1]);
console.log(fruits.length);
console.log(fruits[fruits.length - 1]);
```
**Output**
```text
Apple
Mango
3
Banana
```

## 3. Updating elements

Assign a new value to an existing index to update that element.

```js
const fruits = ["Apple", "Mango"];
fruits[1] = "Orange";

console.log(fruits);
```
**Output**
```text
["Apple", "Orange"]
```

A `const` array can have its elements changed, but the variable cannot be reassigned to a different array.

## 4. Adding and removing elements

| Method | What it does | Return value |
|---|---|---|
| `push(value)` | Adds at the end | New length |
| `pop()` | Removes last element | Removed element |
| `unshift(value)` | Adds at the beginning | New length |
| `shift()` | Removes first element | Removed element |

```js
const items = ["Pen", "Book"];

console.log(items.push("Bag"));
console.log(items.pop());
console.log(items.unshift("Pencil"));
console.log(items.shift());
console.log(items);
```
**Output**
```text
3
Bag
3
Pencil
["Pen", "Book"]
```

These methods change the original array.

## 5. slice() vs splice()

- `slice(start, end)` returns a selected portion. The end index is not included. It does not change the original array.
- `splice(start, deleteCount, ...items)` can remove, insert, or replace elements. It changes the original array.

```js
const values = [10, 20, 30, 40];

console.log(values.slice(1, 3));
console.log(values);

const removed = values.splice(1, 1, 99);
console.log(removed);
console.log(values);
```
**Output**
```text
[20, 30]
[10, 20, 30, 40]
[20]
[10, 99, 30, 40]
```

## 6. Checking arrays and searching

- `Array.isArray(value)` checks whether a value is an array.
- `includes(value)` checks whether an array contains a value.
- `indexOf(value)` returns the first matching index, or `-1` if it is not found.
- `find(callback)` returns the first element that passes a test, or `undefined`.

```js
const fruits = ["Apple", "Mango", "Banana"];

console.log(Array.isArray(fruits));
console.log(fruits.includes("Mango"));
console.log(fruits.indexOf("Orange"));
console.log(fruits.find(fruit => fruit.startsWith("B")));
```
**Output**
```text
true
true
-1
Banana
```

## 7. Looping through arrays

```js
const names = ["Ali", "Sara", "Ahmed"];

for (const name of names) {
  console.log(name);
}
```
**Output**
```text
Ali
Sara
Ahmed
```

## 8. Useful array methods

- `forEach()` runs a callback for each element. It returns `undefined`.
- `map()` creates a new array by transforming each element.
- `filter()` creates a new array with elements that pass a test.
- `reduce()` combines elements into one result.
- `some()` checks whether at least one element passes a test.
- `every()` checks whether all elements pass a test.

See [Array Methods](./16-array-methods.md) for definitions, syntax, examples, and outputs.

## 9. Important rules

- Arrays are objects and use zero-based indexes.
- `length` counts elements; the last index is `length - 1`.
- `push()`, `pop()`, `shift()`, `unshift()`, and `splice()` mutate the original array.
- `slice()`, `map()`, and `filter()` return new arrays.
- Use `Array.isArray()` to check for arrays; `typeof []` returns `"object"`.
