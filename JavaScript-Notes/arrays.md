# 10. Arrays in JavaScript

An array stores an ordered collection of values. Arrays are objects and use zero-based indexes.

## 10.1 Creating arrays

```js
const fruits = ["Apple", "Mango", "Banana"];
const numbers = [10, 20, 30];
const empty = [];
```

## 10.2 Accessing elements

```js
const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Mango
console.log(fruits.length); // 3
```

## 10.3 Updating elements

```js
const fruits = ["Apple", "Mango"];
fruits[1] = "Orange";

console.log(fruits); // ["Apple", "Orange"]
```

The array can be changed even though it is declared with `const`.

## 10.4 Adding and removing elements

```js
const items = ["Pen", "Book"];

items.push("Bag");    // add at end
items.pop();          // remove from end
items.unshift("Pencil"); // add at start
items.shift();        // remove from start
```

## 10.5 `slice()` vs `splice()`

- `slice()` returns a selected portion and does not change the original array.
- `splice()` can add, remove, or replace elements and changes the original array.

```js
const values = [10, 20, 30, 40];

console.log(values.slice(1, 3)); // [20, 30]
values.splice(1, 1);             // removes 20
console.log(values);             // [10, 30, 40]
```

## 10.6 Checking an array

```js
console.log(Array.isArray([1, 2])); // true
```

## 10.7 Looping through arrays

```js
const names = ["Ali", "Sara"];

for (const name of names) {
  console.log(name);
}
```

## 10.8 Useful array methods

`map()` creates a new array by transforming each element. `filter()` keeps elements that pass a test. `find()` returns the first matching element, or `undefined` if none matches.

```js
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(number => number * 2);
const even = numbers.filter(number => number % 2 === 0);
const firstBig = numbers.find(number => number > 3);

console.log(doubled);  // [2, 4, 6, 8, 10]
console.log(even);     // [2, 4]
console.log(firstBig); // 4
```

## 10.9 Checking array contents

```js
const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits.includes("Mango")); // true
console.log(fruits.indexOf("Orange")); // -1
```

Methods such as `map()`, `filter()`, and `slice()` return new arrays. Methods such as `push()`, `pop()`, and `splice()` change the original array.
