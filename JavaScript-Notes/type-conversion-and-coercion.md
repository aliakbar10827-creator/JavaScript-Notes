# Type Conversion and Type Coercion in JavaScript

**Definition:** Type conversion and type coercion both describe changing a value from one data type to another.

## 1. Type conversion (explicit)

**Definition:** Type conversion happens when the programmer deliberately changes a value's type.

### Number()

`Number()` converts a value to a number.

```js
console.log(Number("50"));
console.log(Number("5.5"));
console.log(Number("Hello"));
console.log(Number(""));
```
**Output**
```text
50
5.5
NaN
0
```

### String()

`String()` converts a value to a string.

```js
console.log(String(100));
console.log(String(true));
```
**Output**
```text
100
true
```

### Boolean()

`Boolean()` converts a value to `true` or `false`.

```js
console.log(Boolean(1));
console.log(Boolean(0));
console.log(Boolean("Hello"));
console.log(Boolean(""));
```
**Output**
```text
true
false
true
false
```

## 2. Type coercion (implicit)

**Definition:** Type coercion happens when JavaScript automatically converts a value's type while evaluating an expression.

The `+` operator can join strings. Other arithmetic operators generally try to convert numeric strings to numbers.

```js
console.log("10" + 5);
console.log("10" - 5);
console.log("10" * 2);
console.log("10" / 2);
```
**Output**
```text
105
5
20
5
```

## 3. Truthy and falsy values

- **Truthy:** A value treated like true in a condition.
- **Falsy:** A value treated like false in a condition.

The falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. All other values are truthy, including empty arrays and empty objects.

```js
console.log(Boolean(""));
console.log(Boolean(0));
console.log(Boolean("Ali"));
console.log(Boolean([]));
console.log(Boolean({}));
```
**Output**
```text
false
false
true
true
true
```

## 4. == vs ===

- `==` compares after possible type conversion.
- `===` compares without converting types; both type and value must match.

```js
console.log(10 == "10");
console.log(10 === "10");
```
**Output**
```text
true
false
```

Prefer `===` and `!==` in most code.

## 5. Number(), parseInt(), and parseFloat()

- `Number()` converts the whole value. Extra non-numeric text usually makes the result `NaN`.
- `parseInt()` reads an integer from the beginning of a string.
- `parseFloat()` reads a decimal number from the beginning of a string.

```js
console.log(Number("12px"));
console.log(parseInt("12px", 10));
console.log(parseFloat("3.5rem"));
console.log(parseInt("10.9", 10));
```
**Output**
```text
NaN
12
3.5
10
```

## 6. Checking NaN

`NaN` means Not-a-Number. Use `Number.isNaN()` to check whether a value is exactly `NaN` without converting it first.

```js
console.log(Number.isNaN(NaN));
console.log(Number.isNaN("hello"));
console.log(Number.isNaN(Number("hello")));
```
**Output**
```text
true
false
true
```

## Important rules

- `Number("Hello")` returns `NaN`.
- `Number("")` returns `0`.
- Non-empty strings such as `"0"` and `"false"` are truthy.
- Empty arrays and empty objects are truthy.
- `parseInt()` and `parseFloat()` parse from the start of a string.
- `||` uses truthiness; `??` checks only `null` and `undefined`.
