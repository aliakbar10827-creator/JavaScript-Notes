# 11. Loops in JavaScript

Loops repeat a block of code. A loop usually stops when its condition becomes false or when a control statement stops it.

## 11.1 `for` loop
A `for` loop commonly uses initialization, a condition, and an update.

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
// 1 2 3 4 5
```

## 11.2 `while` loop
Checks its condition before each iteration.

```js
let i = 1;

while (i <= 5) {
  console.log(i);
  i++;
}
```

## 11.3 `do...while` loop
Runs its body at least once, then checks the condition.

```js
let i = 1;

do {
  console.log(i);
  i++;
} while (i <= 5);
```

## 11.4 `for...of`
Iterates over values of iterable objects such as arrays and strings.

```js
const fruits = ["Apple", "Mango", "Banana"];

for (const fruit of fruits) {
  console.log(fruit);
}
```

## 11.5 `for...in`
Iterates over enumerable property keys of an object. For arrays, it gives index keys; use `for...of` when you want array values.

```js
const person = { name: "Ali", age: 16 };

for (const key in person) {
  console.log(key, person[key]);
}
```

## 11.6 `break`
Immediately exits the nearest loop.

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) break;
  console.log(i);
}
// 1 2
```

## 11.7 `continue`
Skips the rest of the current iteration and continues with the next one.

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) continue;
  console.log(i);
}
// 1 2 4 5
```

## 11.8 Nested loops
A nested loop is a loop inside another loop.

```js
for (let i = 1; i <= 3; i++) {
  for (let j = 1; j <= 2; j++) {
    console.log(i, j);
  }
}
```

## Important
- Make sure a `while` loop can eventually become false; otherwise it may run forever.
- `for...of` is usually best for iterable values.
- `for...in` is for object keys.
- `break` exits; `continue` skips one iteration.

## 11.9 Looping with an index

A traditional `for` loop is useful when you need the index as well as the value.

```js
const colors = ["Red", "Green", "Blue"];

for (let index = 0; index < colors.length; index++) {
  console.log(index, colors[index]);
}
```

## 11.10 Choosing a loop

- Use `for...of` to read values from arrays, strings, and other iterables.
- Use `for...in` to enumerate an object's property keys.
- Use `for` when you need an index or custom update step.
- Use `while` when the number of repetitions is not known in advance.

Avoid changing the array you are iterating over unless you understand how that affects the loop.
