# Numbers and Math in JavaScript

**Definition:** JavaScript uses the `number` type for most integers and decimal numbers. The built-in `Math` object provides common mathematical operations.

## 1. Number values

```js
const whole = 25;
const decimal = 5.5;

console.log(typeof whole);
console.log(typeof decimal);
```
**Output**
```text
number
number
```

JavaScript's `number` type uses floating-point arithmetic, so some decimal calculations can have tiny precision differences.

## 2. Math.round()

Rounds to the nearest integer.

```js
console.log(Math.round(4.4));
console.log(Math.round(4.5));
```
**Output**
```text
4
5
```

## 3. Math.floor()

Rounds down to the greatest integer less than or equal to the number.

```js
console.log(Math.floor(4.9));
console.log(Math.floor(-4.1));
```
**Output**
```text
4
-5
```

## 4. Math.ceil()

Rounds up to the smallest integer greater than or equal to the number.

```js
console.log(Math.ceil(4.1));
console.log(Math.ceil(4.9));
```
**Output**
```text
5
5
```

## 5. Math.trunc()

Removes the decimal part without rounding.

```js
console.log(Math.trunc(4.9));
console.log(Math.trunc(-4.9));
```
**Output**
```text
4
-4
```

## 6. Math.random()

Returns a pseudo-random number greater than or equal to 0 and less than 1.

```js
console.log(Math.random());
```
**Output:** A different decimal from `0` (inclusive) up to, but not including, `1`.

**Random integer from 1 to 6**
```js
const dice = Math.floor(Math.random() * 6) + 1;
console.log(dice);
```
**Possible output:** Any whole number from `1` to `6`.

**Random integer between min and max (inclusive)**
```js
function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(randomInt(10, 20));
```
**Possible output:** Any whole number from `10` to `20`.

**Rule:** This formula assumes `min` and `max` are integers and `min` is not greater than `max`.

## 7. Other useful Math methods

```js
console.log(Math.max(10, 25, 5));
console.log(Math.min(10, 25, 5));
console.log(Math.abs(-12));
console.log(Math.sqrt(81));
console.log(Math.pow(2, 3));
```
**Output**
```text
25
5
12
9
8
```

## 8. Rounding to the nearest 0.5

Multiply by 2, round to an integer, then divide by 2.

```js
const number = 4.3;
const rounded = Math.round(number * 2) / 2;

console.log(rounded);
```
**Output**
```text
4.5
```

## Important rules

- `Math.floor()` rounds down; `Math.ceil()` rounds up.
- `Math.round()` rounds to the nearest integer.
- `Math.random()` never returns 1.
- Use `Math.floor(Math.random() * (max - min + 1)) + min` for an inclusive random integer range when the bounds are integers and `min <= max`.
- `Math.random()` is not suitable for security-sensitive random values.
