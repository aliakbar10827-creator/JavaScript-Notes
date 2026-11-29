# Conditional Statements in JavaScript

**Definition:** Conditional statements allow JavaScript to make decisions. They run different code depending on whether a condition is true or false.

## 1. if

The `if` statement runs its block only when the condition is truthy.

```js
const age = 20;

if (age >= 18) {
  console.log("You are an adult");
}
```
**Output**
```text
You are an adult
```

## 2. if...else

Runs one block if the condition is truthy and another if it is falsy.

```js
const age = 15;

if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```
**Output**
```text
Minor
```

## 3. else if

Use `else if` to check several conditions. The first truthy condition's block runs; later conditions are skipped.

```js
const marks = 75;

if (marks >= 90) {
  console.log("A Grade");
} else if (marks >= 70) {
  console.log("B Grade");
} else {
  console.log("Needs improvement");
}
```
**Output**
```text
B Grade
```

## 4. Nested if

A nested `if` is an `if` statement inside another `if` statement.

```js
const age = 20;
const hasID = true;

if (age >= 18) {
  if (hasID) {
    console.log("You can enter");
  }
}
```
**Output**
```text
You can enter
```

## 5. switch

A `switch` statement compares one expression with different `case` values.

```js
const day = 2;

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
**Output**
```text
Tuesday
```

- `case` gives a value to compare.
- `break` exits the switch.
- `default` runs when no case matches.
- Without `break`, execution can continue into the next case (fall-through).

## 6. Ternary operator

The ternary operator is a short expression for choosing between two values.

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

## 7. Truthy and falsy values

JavaScript converts a condition to a Boolean when checking it.

Falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. All other values are truthy, including `[]` and `{}`.

```js
const username = "";

if (username) {
  console.log("Username entered");
} else {
  console.log("Please enter a username");
}
```
**Output**
```text
Please enter a username
```

## 8. Combining conditions

- `&&` (AND): both sides must be truthy.
- `||` (OR): at least one side must be truthy.
- `!` (NOT): reverses truthiness.

```js
const age = 20;
const hasTicket = true;

if (age >= 18 && hasTicket) {
  console.log("Entry allowed");
}
```
**Output**
```text
Entry allowed
```

## Important rules

- JavaScript checks the condition before running an `if` block.
- Use `===` for strict comparisons in most cases.
- In an `if...else if` chain, only the first truthy branch runs.
- Use curly braces to group statements clearly.
- A condition can use any value; JavaScript converts it to a Boolean for the decision.
