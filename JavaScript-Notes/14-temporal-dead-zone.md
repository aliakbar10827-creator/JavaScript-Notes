# Temporal Dead Zone (TDZ) in JavaScript

**Definition:** The Temporal Dead Zone (TDZ) is the time between entering a scope and the point where a `let` or `const` variable is initialized. Accessing that variable during this time causes a `ReferenceError`.

## 1. TDZ with let

```js
{
  // The variable exists in this scope but is not initialized yet.
  // console.log(city); // ReferenceError
  let city = "Quetta";
  console.log(city);
}
```
**Output**
```text
Quetta
```

If you remove the comment and access `city` before its declaration:

```js
{
  console.log(city);
  let city = "Quetta";
}
```
**Output:** A `ReferenceError` occurs. The exact error message can differ between JavaScript environments.

## 2. TDZ with const

```js
{
  // console.log(rate); // ReferenceError
  const rate = 5;
  console.log(rate);
}
```
**Output**
```text
5
```

Accessing `rate` before initialization also causes a `ReferenceError`.

## 3. TDZ compared with var

A `var` declaration is hoisted and initialized with `undefined`. A `let` or `const` binding is hoisted too, but cannot be accessed before initialization.

```js
console.log(firstName);
var firstName = "Ali";
```
**Output**
```text
undefined
```

## 4. Important rules

- TDZ applies to `let` and `const`, not `var`.
- It begins when the scope is entered.
- The variable becomes usable after its declaration is initialized.
- Declaring a variable does not mean it is already safe to access.
- Good practice: initialize variables before using them.

**Connection:** See [Hoisting](./13-hoisting.md) to understand why declarations are processed before code execution.
