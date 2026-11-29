# Array Methods in JavaScript

**Definition:** Array methods are built-in functions that help us read, search, add, remove, transform, and test array elements.

Use this array for the examples:

```js
const numbers = [1, 2, 3, 4, 5];
```

## 1. forEach()

Runs a callback once for each array element. It returns `undefined`; it is used for performing an action, not creating a new array.

```js
numbers.forEach(number => {
  console.log(number);
});
```
**Output**
```text
1
2
3
4
5
```

## 2. map()

Creates a new array by running a callback on every element.

```js
const doubled = numbers.map(number => number * 2);
console.log(doubled);
```
**Output**
```text
[2, 4, 6, 8, 10]
```

## 3. filter()

Creates a new array containing elements that pass the callback test.

```js
const even = numbers.filter(number => number % 2 === 0);
console.log(even);
```
**Output**
```text
[2, 4]
```

## 4. find()

Returns the first element that passes the test. If none passes, it returns `undefined`.

```js
const firstBig = numbers.find(number => number > 3);
console.log(firstBig);
```
**Output**
```text
4
```

## 5. findIndex()

Returns the index of the first element that passes the test, or `-1` if no element matches.

```js
const index = numbers.findIndex(number => number > 3);
console.log(index);
```
**Output**
```text
3
```

## 6. reduce()

Runs a callback to combine the array into one accumulated result.

**Syntax**
```js
array.reduce((accumulator, currentValue) => {
  return updatedAccumulator;
}, initialValue);
```

```js
const total = numbers.reduce((sum, number) => sum + number, 0);
console.log(total);
```
**Output**
```text
15
```

The initial value `0` is the starting accumulator.

## 7. some() and every()

- `some()` returns true if at least one element passes the test.
- `every()` returns true only if all elements pass the test.

```js
console.log(numbers.some(number => number > 4));
console.log(numbers.every(number => number > 0));
```
**Output**
```text
true
true
```

## 8. includes() and indexOf()

```js
console.log(numbers.includes(3));
console.log(numbers.indexOf(5));
console.log(numbers.indexOf(10));
```
**Output**
```text
true
4
-1
```

## 9. sort()

Sorts the original array. For numbers, provide a compare function to sort numerically.

```js
const values = [40, 5, 100, 25];

values.sort((a, b) => a - b);
console.log(values);
```
**Output**
```text
[5, 25, 40, 100]
```

Use `(a, b) => b - a` for descending numeric order. Without a compare function, values are sorted as strings.

## 10. join()

Joins array elements into a string with a chosen separator.

```js
const fruits = ["Apple", "Mango", "Banana"];
console.log(fruits.join(" - "));
```
**Output**
```text
Apple - Mango - Banana
```

## Important differences

| Method | Main purpose | Returns |
|---|---|---|
| `forEach()` | Perform an action for each item | `undefined` |
| `map()` | Transform every item | New array |
| `filter()` | Keep matching items | New array |
| `find()` | Find first matching item | Element or `undefined` |
| `reduce()` | Combine items | One accumulated value |
| `some()` | Test whether any item matches | Boolean |
| `every()` | Test whether all items match | Boolean |

**Important:** `map()` and `filter()` do not change the original array. `sort()` changes the original array.
