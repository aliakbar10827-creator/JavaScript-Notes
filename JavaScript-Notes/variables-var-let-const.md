# Variables in JavaScript: var, let, and const

**Definition:** A variable is a named place in a program that refers to a value. Variables let us store information and use it later.

JavaScript has three main variable declaration keywords: `var`, `let`, and `const`.

## 1. var

`var` is the older way to declare a variable. It can be reassigned and redeclared in the same scope. It is function-scoped, not block-scoped.

```js
var name = "Ali";
name = "Ahmed";
var name = "Sara";

console.log(name);
```
**Output**
```text
Sara
```

## 2. let

`let` declares a block-scoped variable. It can be reassigned, but cannot be redeclared in the same scope.

```js
let age = 16;
age = 17;

console.log(age);
```
**Output**
```text
17
```

## 3. const

`const` declares a block-scoped variable that cannot be reassigned. It must receive an initial value when it is declared.

```js
const country = "Pakistan";
console.log(country);

// country = "Canada"; // TypeError: Assignment to constant variable
```
**Output**
```text
Pakistan
```

A `const` array or object can still have its contents changed. The variable itself cannot be assigned a new array or object.

```js
const user = { name: "Ali" };
user.name = "Ahmed";

const numbers = [1, 2];
numbers.push(3);

console.log(user.name);
console.log(numbers);
```
**Output**
```text
Ahmed
[1, 2, 3]
```

## 4. Declaration, initialization, and reassignment

- **Declaration:** Creating a variable name.
- **Initialization:** Giving the variable its first value.
- **Reassignment:** Giving an already-declared variable a new value.

```js
let score;       // declaration
score = 100;     // initialization
score = 150;     // reassignment

console.log(score);
```
**Output**
```text
150
```

## 5. Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function/global | Block | Block |
| Reassignment | Allowed | Allowed | Not allowed |
| Same-scope redeclaration | Allowed | Not allowed | Not allowed |
| Hoisted | Yes | Yes | Yes |
| Access before initialization | `undefined` after hoisting | TDZ error | TDZ error |
| Must initialize at declaration | No | No | Yes |

## 6. Variable naming rules

- Names can contain letters, digits, underscores (`_`), and dollar signs (`$`).
- Names cannot start with a digit.
- Names cannot contain spaces.
- Names are case-sensitive: `age` and `Age` are different.
- Reserved words such as `if` and `for` cannot be used as variable names.
- Use meaningful names such as `firstName` or `totalPrice`.

```js
let firstName = "Ali";
let user_age = 16;
let $price = 500;

console.log(firstName);
console.log(user_age);
console.log($price);
```
**Output**
```text
Ali
16
500
```

## 7. Best practice

- Prefer `const` when you do not need to reassign the variable.
- Use `let` when you need to assign a new value later.
- Avoid `var` in modern code unless you specifically need its behavior.
- Declare variables before using them.

**Related topics:** [Reassignment and Redeclaration](./reassignment-and-redeclaration.md), [Scope](./scope-global-block-function.md), and [Hoisting](./hoisting.md).
