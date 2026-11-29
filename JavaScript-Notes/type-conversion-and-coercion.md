# 9. Type Conversion and Type Coercion

Type conversion and coercion describe how JavaScript changes values from one data type to another.

## 9.1 Explicit type conversion
Explicit conversion happens when the programmer deliberately converts a value.

```js
let value = "100";
let numberValue = Number(value);

console.log(numberValue);        // 100
console.log(typeof numberValue); // number
```

Common conversion functions:

### `Number()`
Converts a value to a number. Invalid numeric text becomes `NaN`.

```js
console.log(Number("50"));   // 50
console.log(Number("5.5"));  // 5.5
console.log(Number("Hello")); // NaN
console.log(Number(""));     // 0
```

### `String()`
Converts a value to a string.

```js
console.log(String(100));  // "100"
console.log(String(true)); // "true"
```

### `Boolean()`
Converts a value to `true` or `false`.

```js
console.log(Boolean(1));       // true
console.log(Boolean(0));       // false
console.log(Boolean("Hello")); // true
console.log(Boolean(""));      // false
```

## 9.2 Implicit type coercion
Coercion happens when JavaScript automatically converts values during an operation.

```js
let value = "10";
let result = value + 5;

console.log(result);        // "105"
console.log(typeof result); // string
```

The `+` operator concatenates when a string is involved.

Other arithmetic operators often convert numeric strings to numbers:

```js
console.log("10" - 5); // 5
console.log("10" * 2); // 20
console.log("10" / 2); // 5
```

## 9.3 Truthy and falsy values
A value is truthy if it behaves like `true` in a Boolean context, and falsy if it behaves like `false`.

The falsy values are:
- `false`
- `0` and `-0`
- `0n`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

Examples of truthy values include `"0"`, `"false"`, non-empty strings, non-zero numbers, `[]`, and `{}`.

```js
console.log(Boolean(""));      // false
console.log(Boolean(0));       // false
console.log(Boolean("Ali"));   // true
console.log(Boolean([]));      // true
console.log(Boolean({}));      // true
```

## 9.4 `==` versus `===`
- `==` compares after applying type coercion when needed.
- `===` compares without converting the types.

```js
console.log(10 == "10");  // true
console.log(10 === "10"); // false
```

Prefer strict equality (`===`) unless you have a clear reason to use loose equality.

## Important
- `Number("hello")` produces `NaN`, not an exception.
- `NaN` is falsy, and `NaN === NaN` is false. Use `Number.isNaN()` to test for it.
- Empty arrays and empty objects are truthy.
- `??` checks only `null` and `undefined`; `||` uses truthiness.

## 9.5 Converting strings to numbers

`Number()` converts the whole value, while `parseInt()` and `parseFloat()` parse a number from the beginning of a string.

```js
console.log(Number("12px"));       // NaN
console.log(parseInt("12px", 10)); // 12
console.log(parseFloat("3.5rem")); // 3.5
```

Use `Number.isNaN(value)` when you need to check whether a result is specifically `NaN`.

## 9.6 Common conversion surprises

```js
console.log(Number(null));      // 0
console.log(Number(undefined)); // NaN
console.log(Boolean("0"));      // true
console.log(Boolean("false"));  // true
```

A non-empty string is truthy even when its text looks like `false` or `0`.
