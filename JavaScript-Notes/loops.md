# 11. Loops in JavaScript

A loop repeats a block of code while a condition is true. Loops help us perform the same task multiple times without writing the same code again and again.

## 11.1 `for` Loop

A `for` loop is used when you know how many times you want to repeat the code.

**Syntax:**

```js
for (initialization; condition; update) {
    // code to repeat
}
```

**Example:**

```js
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

**Output:**
```
1
2
3
4
5
```

## 11.2 `while` Loop

A `while` loop repeats the code as long as its condition is true. It checks the condition before running the code.

**Example:**

```js
let i = 1;

while (i <= 3) {
    console.log(i);
    i++;
}
```

**Output:**
```
1
2
3
```

## 11.3 `do...while` Loop

A `do...while` loop runs the code at least once, then checks the condition.

**Example:**

```js
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 3);
```

**Output:**
```
1
2
3
```

## 11.4 `for...of` Loop

A `for...of` loop is used to get values from an iterable, such as an array or a string.

**Example:**

```js
let fruits = ["Apple", "Mango", "Banana"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

**Output:**
```
Apple
Mango
Banana
```

## 11.5 `for...in` Loop

A `for...in` loop is used to get the property keys of an object.

**Example:**

```js
let person = {
    name: "Ali",
    age: 16
};

for (let key in person) {
    console.log(key, person[key]);
}
```

**Output:**
```
name Ali
age 16
```

**Important:** Use `for...of` for array values and `for...in` for object keys.

## 11.6 `break` Statement

The `break` statement immediately stops the loop.

**Example:**

```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        break;
    }
    console.log(i);
}
```

**Output:**
```
1
2
```

## 11.7 `continue` Statement

The `continue` statement skips the current iteration and moves to the next iteration.

**Example:**

```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }
    console.log(i);
}
```

**Output:**
```
1
2
4
5
```

## 11.8 Nested Loops

A nested loop is a loop inside another loop. The inner loop runs completely for each iteration of the outer loop.

**Example:**

```js
for (let i = 1; i <= 2; i++) {
    for (let j = 1; j <= 2; j++) {
        console.log(i, j);
    }
}
```

**Output:**
```
1 1
1 2
2 1
2 2
```

## 11.9 Looping Through an Array Using an Index

A `for` loop can use an index to access each array element.

**Example:**

```js
let colors = ["Red", "Green", "Blue"];

for (let i = 0; i < colors.length; i++) {
    console.log(i, colors[i]);
}
```

**Output:**
```
0 Red
1 Green
2 Blue
```

## 11.10 Important Differences

| Loop | Use |
|---|---|
| `for` | When you know how many times to repeat |
| `while` | When you repeat while a condition is true |
| `do...while` | When the code must run at least once |
| `for...of` | To get values from arrays and strings |
| `for...in` | To get keys from objects |

## Important Points

- A loop repeats code while its condition allows it.
- Make sure the condition can become false; otherwise, you may create an infinite loop.
- `break` stops the loop.
- `continue` skips the current iteration.
- A nested loop is a loop inside another loop.
