# 8. Operators in JavaScript

Operators are symbols used to perform operations on values and variables, such as calculations, comparisons, assignments, and logical decisions.

## 8.1 Arithmetic operators
Arithmetic operators perform mathematical calculations.

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder (modulus) |
| `**` | Exponentiation |

```js
let a = 10;
let b = 3;

console.log(a + b); // 13
console.log(a - b); // 7
console.log(a * b); // 30
console.log(a / b); // 3.3333333333333335
console.log(a % b); // 1
console.log(2 ** 3); // 8
```

## 8.2 Assignment operators
Assignment operators assign or update values.

| Operator | Example | Equivalent |
|---|---|---|
| `=` | `a = 10` | Assign 10 |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

```js
let total = 10;
total += 5;
console.log(total); // 15
total -= 3;
console.log(total); // 12
```

## 8.3 Comparison operators
Comparison operators return a Boolean (`true` or `false`).

| Operator | Meaning |
|---|---|
| `==` | Equal after type conversion may occur |
| `===` | Strict equality (value and type) |
| `!=` | Not equal (with coercion) |
| `!==` | Strict not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```js
console.log(10 == "10");  // true
console.log(10 === "10"); // false
console.log(10 !== "10"); // true
console.log(5 < 10);      // true
```

Prefer `===` and `!==` in most code.

## 8.4 Logical operators
Logical operators combine or reverse conditions.

| Operator | Meaning |
|---|---|
| `&&` | AND: both sides must be truthy |
| `||` | OR: returns the first truthy operand |
| `!` | NOT: converts to Boolean and reverses it |

```js
let age = 20;
console.log(age > 18 && age < 30); // true
console.log(age > 25 || age < 30); // true
console.log(!(age > 18));          // false
```

Note: `&&` and `||` return operand values, not necessarily `true` or `false`.

## 8.5 Increment and decrement
`++` increases a numeric variable by 1; `--` decreases it by 1.

- `++a` (pre-increment): updates first, then returns the new value.
- `a++` (post-increment): returns the old value, then updates.
- The same rule applies to `--`.

```js
let a = 5;

console.log(++a); // 6
console.log(a++); // 6
console.log(--a); // 6
console.log(a--); // 6
console.log(a);   // 5
```

## 8.6 Ternary operator
The ternary operator is a short expression for choosing between two values.

Syntax:

```js
condition ? valueIfTrue : valueIfFalse;
```

```js
let age = 20;
let result = age >= 18 ? "Adult" : "Minor";
console.log(result); // Adult
```

## 8.7 Nullish coalescing (`??`)
Returns the right-hand value only when the left-hand value is `null` or `undefined`.

```js
let username = null;
console.log(username ?? "Guest"); // Guest

console.log(0 ?? 10);      // 0
console.log(false ?? true); // false
console.log("" ?? "Hello"); // ""
```

## 8.8 Optional chaining (`?.`)
Safely accesses a property or method when the value before `?.` may be `null` or `undefined`.

```js
const user = { name: "Ali" };

console.log(user.name);         // Ali
console.log(user.address?.city); // undefined
```

Without optional chaining, trying to access a property of `undefined` or `null` throws a `TypeError`.

## 8.9 Other useful operator groups
- Bitwise: `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`
- `typeof`: checks a value's type.
- `in`: checks whether a property exists in an object.
- `instanceof`: checks whether an object is an instance of a constructor.
- Spread/rest syntax (`...`): used in arrays, objects, and function parameters (covered in its own topic).

```js
console.log(typeof "hello"); // string
console.log("name" in { name: "Ali" }); // true
```

## 8.10 Operator precedence

When an expression contains several operators, precedence determines which operations happen first. Parentheses make the intended order clearer.

```js
const result1 = 2 + 3 * 4;   // 14
const result2 = (2 + 3) * 4; // 20

console.log(result1, result2);
```

## 8.11 Logical assignment operators

Logical assignment operators update a variable only under certain conditions.

```js
let username = "";
username ||= "Guest"; // assigns because username is falsy

let settings = null;
settings ??= {}; // assigns because settings is nullish

console.log(username); // "Guest"
console.log(settings); // {}
```
