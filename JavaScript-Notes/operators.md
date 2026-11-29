# 8. Operators in JavaScript

Operators are symbols used to perform actions on values and variables, such as calculations, comparisons, and assigning values.

## 8.1 Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations.

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `**` | Power (exponentiation) |

**Example:**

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

**Output:**
```
13
7
30
3.3333333333333335
1
8
```

## 8.2 Assignment Operators

Assignment operators are used to assign a value to a variable or update its value.

| Operator | Example | Same as |
|---|---|---|
| `=` | `a = 10` | Assigns 10 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

**Example:**

```js
let total = 10;

total += 5;
console.log(total);

total -= 3;
console.log(total);
```

**Output:**
```
15
12
```

## 8.3 Comparison Operators

Comparison operators compare two values and return `true` or `false`.

| Operator | Meaning |
|---|---|
| `==` | Equal (allows type conversion) |
| `===` | Strictly equal (same value and type) |
| `!=` | Not equal (allows type conversion) |
| `!==` | Strictly not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

**Example:**

```js
console.log(10 == "10");
console.log(10 === "10");
console.log(10 != "5");
console.log(10 !== "10");
console.log(5 < 10);
```

**Output:**
```
true
false
true
true
true
```

**Important Difference:**
- `==` compares values after possible type conversion.
- `===` compares both value and data type.
- It is usually better to use `===` and `!==`.

## 8.4 Logical Operators

Logical operators are used to combine or reverse conditions.

| Operator | Meaning |
|---|---|
| `&&` | AND — both conditions must be true |
| `||` | OR — at least one condition must be true |
| `!` | NOT — reverses a Boolean value |

**Example:**

```js
let age = 20;

console.log(age > 18 && age < 30);
console.log(age > 25 || age < 30);
console.log(!(age > 18));
```

**Output:**
```
true
true
false
```

**Important:** `&&` and `||` can return one of their operand values, not only `true` or `false`.

## 8.5 Increment and Decrement Operators

- `++` increases a number by 1.
- `--` decreases a number by 1.

**Pre-increment (`++a`):** Increases the value first, then returns the new value.

**Post-increment (`a++`):** Returns the old value first, then increases it.

The same pre and post rules apply to decrement (`--`).

**Example:**

```js
let a = 5;

console.log(++a);
console.log(a++);
console.log(--a);
console.log(a--);
console.log(a);
```

**Output:**
```
6
6
6
6
5
```

## 8.6 Ternary Operator

The ternary operator is a short way to write a simple `if...else` condition. It chooses one of two values.

**Syntax:**

```js
condition ? valueIfTrue : valueIfFalse;
```

**Example:**

```js
let age = 20;

let result = age >= 18 ? "Adult" : "Minor";

console.log(result);
```

**Output:**
```
Adult
```

## 8.7 Nullish Coalescing Operator (`??`)

The nullish coalescing operator returns the right-hand value only when the left-hand value is `null` or `undefined`.

**Example:**

```js
let username = null;

console.log(username ?? "Guest");
console.log(0 ?? 10);
```

**Output:**
```
Guest
0
```

## 8.8 Optional Chaining Operator (`?.`)

Optional chaining safely accesses an object property. If the value before `?.` is `null` or `undefined`, it returns `undefined` instead of causing an error.

**Example:**

```js
let user = {
    name: "Ali"
};

console.log(user.name);
console.log(user.address?.city);
```

**Output:**
```
Ali
undefined
```

## 8.9 Other Useful Operators

| Operator | Meaning |
|---|---|
| `typeof` | Checks the data type of a value |
| `in` | Checks whether a property exists in an object |
| `instanceof` | Checks whether an object belongs to a constructor's type |
| `&`, `|`, `^` | Bitwise operators |
| `...` | Spread or rest syntax, depending on where it is used |

**Example:**

```js
console.log(typeof "Hello");
console.log("name" in { name: "Ali" });
```

**Output:**
```
string
true
```

## 8.10 Operator Precedence

Operator precedence decides which operation is performed first when an expression contains multiple operators. Parentheses can change the order.

**Example:**

```js
let result1 = 2 + 3 * 4;
let result2 = (2 + 3) * 4;

console.log(result1);
console.log(result2);
```

**Output:**
```
14
20
```

## 8.11 Logical Assignment Operators

Logical assignment operators update a variable only when a condition is met.

| Operator | Meaning |
|---|---|
| `&&=` | Assigns the right value if the left value is truthy |
| `||=` | Assigns the right value if the left value is falsy |
| `??=` | Assigns the right value if the left value is `null` or `undefined` |

**Example:**

```js
let username = "";

username ||= "Guest";

let settings = null;

settings ??= {};

console.log(username);
console.log(settings);
```

**Output:**
```
Guest
{}
```

## Important Points

- Arithmetic operators perform calculations.
- Assignment operators assign or update values.
- Comparison operators return `true` or `false`.
- Logical operators combine or reverse conditions.
- Pre-increment updates first; post-increment returns the old value first.
- The ternary operator is a short form of `if...else`.
- Use parentheses to make operator order clear.
