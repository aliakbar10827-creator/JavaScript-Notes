# 10. Arrays in JavaScript

An array stores an ordered collection of values. Arrays are objects and use zero-based indexes.

## 10.1 Creating arrays

**Definition:** An array is a special variable that stores multiple values in a single variable. Arrays are written using square brackets `[]`, and values are separated by commas.

**Syntax:**

```js
const arrayName = [value1, value2, value3];
```

**Important information:**
- Arrays can store multiple values in one variable.
- Arrays can contain strings, numbers, and other data types.
- An empty array is written as `[]`.

**Example:**

```js
const fruits = ["Apple", "Mango", "Banana"];
const numbers = [10, 20, 30];
const empty = [];
```

## 10.2 Accessing elements

**Definition:** Accessing elements means retrieving a particular value from an array using its index number.

**Syntax:**

```js
arrayName[index];
```

**Important information:**
- Array indexes start from `0`, not `1`.
- The first element has index `0`, and the second element has index `1`.
- The `length` property tells us how many elements an array contains.

**Example:**

```js
const fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Mango
console.log(fruits.length); // 3
```

## 10.3 Updating elements

**Definition:** Updating elements means changing an existing value in an array by assigning a new value to its index.

**Syntax:**

```js
arrayName[index] = newValue;
```

**Important information:**
- You can change an existing array element by using its index.
- An array declared with `const` can still have its elements changed.
- You cannot reassign the entire `const` array to a new array.

**Example:**

```js
const fruits = ["Apple", "Mango"];
fruits[1] = "Orange";

console.log(fruits); // ["Apple", "Orange"]
```

## 10.4 Adding and removing elements

**Definition:** JavaScript provides array methods to add new elements and remove existing elements from an array.

**Important methods:**

| Method | Purpose |
| --- | --- |
| `push()` | Adds an element at the end. |
| `pop()` | Removes the last element. |
| `unshift()` | Adds an element at the beginning. |
| `shift()` | Removes the first element. |

**Syntax:**

```js
arrayName.push(value);
arrayName.pop();
arrayName.unshift(value);
arrayName.shift();
```

**Important information:**
- `push()` and `unshift()` add elements.
- `pop()` and `shift()` remove elements.
- These methods change the original array.

**Example:**

```js
const items = ["Pen", "Book"];

items.push("Bag");       // add at end
items.pop();             // remove from end
items.unshift("Pencil"); // add at start
items.shift();           // remove from start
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

**Definition:** Checking an array means finding out whether a value is an array or not. JavaScript provides the `Array.isArray()` method for this purpose.

**Syntax:**

```js
Array.isArray(value);
```

**Important information:**
- `Array.isArray()` returns `true` if the value is an array.
- It returns `false` if the value is not an array.
- It is useful because JavaScript arrays are also objects.

**Example:**

```js
const fruits = ["Apple", "Mango"];
const name = "Ali";

console.log(Array.isArray(fruits)); // true
console.log(Array.isArray(name));   // false
```

**Output:**

```text
true
false
```

**Explanation of output:**
- The first `true` appears because `fruits` is an array.
- The second `false` appears because `name` is a string, not an array.

## 10.7 Looping through arrays

**Definition:** Looping through an array means accessing its elements one by one using a loop. It is useful when you want to display or process every element without writing separate code for each one.

**Syntax (for...of loop):**

```js
for (const element of arrayName) {
  // code to run for each element
}
```

**Important information:**
- The `for...of` loop visits each element in an array one by one.
- The variable stores the current element during each iteration.
- The loop stops automatically after the last element.

**Example:**

```js
const names = ["Ali", "Sara", "Ahmed"];

for (const name of names) {
  console.log(name);
}
```

**Output:**

```text
Ali
Sara
Ahmed
```

**Explanation of output:**
- The loop first prints `Ali`.
- Then it prints `Sara`.
- Finally, it prints `Ahmed`.
- Each name appears on a separate line because `console.log()` prints the value on a new line.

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
