# Loops in JavaScript

**Definition:** A loop repeats a block of code while its rules allow it to continue. Loops help perform repeated tasks without writing the same statements many times.

## 1. for loop

Use a `for` loop when you want to control the starting value, condition, and update in one place.

**Syntax**
```js
for (initialization; condition; update) {
  // code to repeat
}
```

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```
**Output**
```text
1
2
3
4
5
```

## 2. while loop

A `while` loop checks its condition before each run. It may run zero times if the condition is false at the start.

```js
let i = 1;

while (i <= 3) {
  console.log(i);
  i++;
}
```
**Output**
```text
1
2
3
```

## 3. do...while loop

A `do...while` loop runs its body first and checks the condition afterward. Therefore, it always runs at least once.

```js
let i = 1;

do {
  console.log(i);
  i++;
} while (i <= 3);
```
**Output**
```text
1
2
3
```

## 4. for...of loop

A `for...of` loop reads values from an iterable, such as an array or string.

```js
const fruits = ["Apple", "Mango", "Banana"];

for (const fruit of fruits) {
  console.log(fruit);
}
```
**Output**
```text
Apple
Mango
Banana
```

## 5. for...in loop

A `for...in` loop iterates over enumerable property keys of an object. For arrays, it gives index keys, not the values.

```js
const person = {
  name: "Ali",
  age: 16
};

for (const key in person) {
  console.log(key, person[key]);
}
```
**Output**
```text
name Ali
age 16
```

**Rule:** Prefer `for...of` for array values and `for...in` for object keys. For arrays, avoid relying on `for...in` when you need values or a guaranteed simple index sequence.

## 6. break

`break` immediately exits the nearest loop or switch statement.

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) break;
  console.log(i);
}
```
**Output**
```text
1
2
```

## 7. continue

`continue` skips the rest of the current iteration and moves to the next iteration.

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) continue;
  console.log(i);
}
```
**Output**
```text
1
2
4
5
```

## 8. Nested loops

A nested loop is a loop inside another loop. The inner loop completes its iterations for each iteration of the outer loop.

```js
for (let i = 1; i <= 2; i++) {
  for (let j = 1; j <= 2; j++) {
    console.log(i, j);
  }
}
```
**Output**
```text
1 1
1 2
2 1
2 2
```

## 9. Loop through an array using an index

```js
const colors = ["Red", "Green", "Blue"];

for (let i = 0; i < colors.length; i++) {
  console.log(i, colors[i]);
}
```
**Output**
```text
0 Red
1 Green
2 Blue
```

## Comparison

| Loop | Common use |
|---|---|
| `for` | Repeat with a counter |
| `while` | Repeat while a condition is true |
| `do...while` | Run at least once, then check |
| `for...of` | Read iterable values |
| `for...in` | Read object property keys |

## Important rules

- Update your loop counter when needed; otherwise, an infinite loop may occur.
- `break` exits the nearest loop.
- `continue` skips the current iteration.
- A nested loop is a loop inside another loop.
- Use `const` in `for...of` when you do not reassign the loop variable.
