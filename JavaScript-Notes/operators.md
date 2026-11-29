# Operators in JavaScript

**Definition:** Operators are symbols or keywords that perform operations on values and variables, such as calculations, comparisons, and assignments.

## 1. Arithmetic operators

Arithmetic operators perform mathematical calculations.

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `5 + 2` gives `7` |
| `-` | Subtraction | `5 - 2` gives `3` |
| `*` | Multiplication | `5 * 2` gives `10` |
| `/` | Division | `5 / 2` gives `2.5` |
| `%` | Remainder | `5 % 2` gives `1` |
| `**` | Exponentiation (power) | `2 ** 3` gives `8` |

```js
let a = 10;
let b = 3;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
console.log(2 ** 3);
```
**Output**
```text
13
7
30
3.3333333333333335
1
8
```

## 2. Assignment operators

Assignment operators give a value to a variable or update its existing value.

| Operator | Example | Same as |
|---|---|---|
| `=` | `a = 10` | Assign 10 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

```js
let total = 10;
total += 5;
console.log(total);

total -= 3;
console.log(total);
```
**Output**
```text
15
12
```

## 3. Comparison operators

Comparison operators compare two values and return a Boolean: `true` or `false`.

| Operator | Meaning |
|---|---|
| `==` | Equal after possible type conversion |
| `===` | Strict equality: same type and value |
| `!=` | Not equal after possible type conversion |
| `!==` | Strictly not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

```js
console.log(10 == "10");
console.log(10 === "10");
console.log(10 != "5");
console.log(10 !== "10");
console.log(5 < 10);
```
**Output**
```text
true
false
true
true
true
```

**Important difference:** Prefer `===` and `!==` in most code because they do not perform type conversion.

## 4. Logical operators

Logical operators combine conditions or reverse a Boolean value.

| Operator | Meaning |
|---|---|
| `&&` | AND: both sides must be truthy |
| `||` | OR: at least one side must be truthy |
| `!` | NOT: converts a truthy value to false, or a falsy value to true |

```js
const age = 20;

console.log(age > 18 && age < 30);
console.log(age > 25 || age < 30);
console.log(!(age > 18));
```
**Output**
```text
true
true
false
```

**Important:** `&&` and `||` return one of their operand values; they do not always return `true` or `false`.

## 5. Increment and decrement

- `++` increases a number by 1.
- `--` decreases a number by 1.
- **Prefix** (`++a`, `--a`) changes the value first and then produces the new value.
- **Postfix** (`a++`, `a--`) produces the old value first and then changes the variable.

```js
let a = 5;

console.log(++a);
console.log(a++);
console.log(--a);
console.log(a--);
console.log(a);
```
**Output**
```text
6
6
6
6
5
```

## 6. Ternary operator

The ternary operator is a short expression for choosing between two values based on a condition.

**Syntax**
```js
condition ? valueIfTrue : valueIfFalse;
```

```js
const age = 20;
const result = age >= 18 ? "Adult" : "Minor";

console.log(result);
```
**Output**
```text
Adult
```

## 7. Nullish coalescing (??)

Returns the right-hand value only if the left-hand value is `null` or `undefined`.

```js
console.log(null ?? "Guest");
console.log(0 ?? 10);
console.log("" ?? "Default");
```
**Output**
```text
Guest
0

```

## 8. Optional chaining (?.)

Safely reads a property or calls a method. If the value before `?.` is `null` or `undefined`, the expression returns `undefined` instead of throwing a TypeError.

```js
const user = { name: "Ali" };

console.log(user.name);
console.log(user.address?.city);
```
**Output**
```text
Ali
undefined
```

## 9. Other useful operators

| Operator | Purpose |
|---|---|
| `typeof` | Returns a string describing the type |
| `in` | Checks whether a property exists in an object or its prototype chain |
| `instanceof` | Checks whether a constructor's prototype appears in an object's prototype chain |
| `...` | Spread or rest syntax, depending on where it is used |

```js
console.log(typeof "Hello");
console.log("name" in { name: "Ali" });
```
**Output**
```text
string
true
```

## 10. Operator precedence

Operator precedence determines which operation is evaluated first. Parentheses can make the intended order clear.

```js
console.log(2 + 3 * 4);
console.log((2 + 3) * 4);
```
**Output**
```text
14
20
```

## 11. Logical assignment operators

| Operator | Meaning |
|---|---|
| `&&=` | Assigns the right side if the left side is truthy |
| `||=` | Assigns the right side if the left side is falsy |
| `??=` | Assigns the right side if the left side is nullish |

```js
let username = "";
username ||= "Guest";

let settings = null;
settings ??= {};

console.log(username);
console.log(settings);
```
**Output**
```text
Guest
{}
```

## Important rules

- Arithmetic operators calculate values.
- Assignment operators store or update values.
- Comparison operators return Boolean values.
- Use strict comparison (`===`, `!==`) in most cases.
- Prefix increment/decrement changes the value before producing it; postfix produces the old value first.
- Use parentheses to make complex expressions easier to understand.
