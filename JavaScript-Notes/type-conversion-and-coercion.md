# Type Conversion and Type Coercion in JavaScript

Both terms describe changing a value from one data type to another.

## 1. Type Conversion (Explicit)

**Type conversion** happens when the programmer changes a value's type manually.

### Number()

Converts a value to a number.

```javascript
console.log(Number("50"));
console.log(Number("5.5"));
console.log(Number("Hello"));
console.log(Number(""));
```

**Output:**
```
50
5.5
NaN
0
```

### String()

Converts a value to a string.

```javascript
console.log(String(100));
console.log(String(true));
```

**Output:**
```
100
true
```

### Boolean()

Converts a value to `true` or `false`.

```javascript
console.log(Boolean(1));
console.log(Boolean(0));
console.log(Boolean("Hello"));
console.log(Boolean(""));
```

**Output:**
```
true
false
true
false
```

## 2. Type Coercion (Implicit)

**Type coercion** happens when JavaScript automatically changes a value's type during an operation.

```javascript
let value = "10";
let result = value + 5;

console.log(result);
console.log(typeof result);
```

**Output:**
```
105
string
```

The `+` operator joins strings when one operand is a string.

Other arithmetic operators usually convert numeric strings to numbers.

```javascript
console.log("10" - 5);
console.log("10" * 2);
console.log("10" / 2);
```

**Output:**
```
5
20
5
```

## 3. Truthy and Falsy Values

- **Truthy** values behave like `true` in a condition.
- **Falsy** values behave like `false` in a condition.

Falsy values include `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`.

```javascript
console.log(Boolean(""));
console.log(Boolean(0));
console.log(Boolean("Ali"));
console.log(Boolean([]));
console.log(Boolean({}));
```

**Output:**
```
false
false
true
true
true
```

## 4. == vs ===

- `==` compares values after possible type conversion.
- `===` compares value and type without converting them.

```javascript
console.log(10 == "10");
console.log(10 === "10");
```

**Output:**
```
true
false
```

Prefer `===` in most situations.

## 5. Number(), parseInt(), and parseFloat()

- `Number()` converts the complete value.
- `parseInt()` reads an integer from the start of a string.
- `parseFloat()` reads a decimal number from the start of a string.

```javascript
console.log(Number("12px"));
console.log(parseInt("12px", 10));
console.log(parseFloat("3.5rem"));
```

**Output:**
```
NaN
12
3.5
```

## 6. Important rules

- `Number("Hello")` returns `NaN`.
- Empty strings convert to `0` with `Number()`.
- Non-empty strings such as `"0"` and `"false"` are truthy.
- Empty arrays and empty objects are truthy.
- Use `Number.isNaN()` to check whether a value is `NaN`.
- `??` checks only `null` and `undefined`; `||` checks truthiness.

