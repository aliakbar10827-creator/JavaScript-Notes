# 10. Conditional Statements

**Short definition:** Conditional statements help JavaScript make decisions. They run different code depending on whether a condition is true or false.

## 10.1 `if`

**Definition:** The `if` statement runs code only when its condition is true.

**Example:**

```js
let age = 20;

if (age >= 18) {
  console.log("You are an adult");
}
```

**Output:**

```text
You are an adult
```

## 10.2 `if...else`

**Definition:** The `if...else` statement runs one block if the condition is true, and another block if it is false.

**Example:**

```js
let age = 15;

if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

**Output:**

```text
Minor
```

## 10.3 `else if`

**Definition:** Use `else if` when you want to check more than one condition. JavaScript runs the first block whose condition is true.

**Example:**

```js
let marks = 75;

if (marks >= 90) {
  console.log("A Grade");
} else if (marks >= 70) {
  console.log("B Grade");
} else {
  console.log("Needs improvement");
}
```

**Output:**

```text
B Grade
```

## 10.4 Nested `if`

**Definition:** A nested `if` is an `if` statement placed inside another `if` statement.

**Example:**

```js
let age = 20;
let hasID = true;

if (age >= 18) {
  if (hasID) {
    console.log("You can enter");
  }
}
```

**Output:**

```text
You can enter
```

## 10.5 `switch`

**Definition:** A `switch` statement checks one value against different cases and runs the matching case.

**Example:**

```js
let day = 2;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  default:
    console.log("Invalid day");
}
```

**Output:**

```text
Tuesday
```

**Important points:**
- `case` gives a value to check.
- `break` stops the switch after a matching case runs.
- `default` runs when no case matches.

## 10.6 Ternary operator

**Definition:** The ternary operator is a short way to choose between two values using a condition.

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

```text
Adult
```

## 10.7 Truthy and falsy conditions

**Definition:** JavaScript treats some values as true and some as false when they are used in a condition.

**Important points:**
- Falsy values include `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`.
- Most other values are truthy, including empty arrays `[]` and empty objects `{}`.

**Example:**

```js
const username = "";

if (username) {
  console.log("Username entered");
} else {
  console.log("Please enter a username");
}
```

**Output:**

```text
Please enter a username
```

**Explanation:** An empty string (`""`) is falsy, so the `else` block runs.

## 10.8 Combining conditions

**Definition:** You can use logical operators to check more than one condition at the same time.

**Important points:**
- `&&` (AND): Both conditions must be true.
- `||` (OR): At least one condition must be true.
- `!` (NOT): Changes true to false or false to true.

**Example:**

```js
const age = 20;
const hasTicket = true;

if (age >= 18 && hasTicket) {
  console.log("Entry allowed");
}
```

**Output:**

```text
Entry allowed
```

## Important rules

- JavaScript checks the condition before running its code block.
- Use `===` to compare values in most cases.
- In an `if...else if` chain, the first true condition runs.
- Use curly braces `{}` to group the code inside each block.
