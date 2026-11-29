# 10. Conditional Statements

Conditional statements let a program choose which code to run based on a condition.

## 10.1 `if`
Runs its block when the condition is truthy.

```js
let age = 20;

if (age >= 18) {
  console.log("You are an adult");
}
```

## 10.2 `if...else`
Runs one block when the condition is truthy and another when it is falsy.

```js
let age = 15;

if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

## 10.3 `else if`
Checks multiple conditions in order. The first matching branch runs.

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

## 10.4 Nested `if`
An `if` statement inside another `if` statement is called a nested `if`.

```js
let age = 20;
let hasID = true;

if (age >= 18) {
  if (hasID) {
    console.log("You can enter");
  }
}
```

## 10.5 `switch`
A `switch` statement compares an expression against `case` values. `break` prevents execution from falling through to the next case. `default` runs when no case matches.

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

## 10.6 Ternary operator
The ternary operator is an expression that selects one of two values.

```js
let age = 20;
let result = age >= 18 ? "Adult" : "Minor";
console.log(result); // Adult
```

## Important
- Conditions are evaluated using truthiness.
- Use `===` for comparisons in most cases.
- Keep conditions readable; avoid deeply nested branches when simpler logic is possible.

## 10.7 Truthy and falsy conditions

An `if` condition does not need to be exactly `true` or `false`. JavaScript converts its value to a Boolean using truthiness.

Falsy values include `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Empty arrays and empty objects are truthy.

```js
const username = "";

if (username) {
  console.log("Username entered");
} else {
  console.log("Please enter a username");
}
```

## 10.8 Combining conditions

Use `&&` when both conditions must be truthy and `||` when at least one condition must be truthy.

```js
const age = 20;
const hasTicket = true;

if (age >= 18 && hasTicket) {
  console.log("Entry allowed");
}
```
