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

### 3. const

`const` creates a block-scoped variable whose value cannot be changed or reassigned. You must give it a value when declaring it.

```javascript
const country = "Pakistan";
console.log(country);

// country = "Canada"; // TypeError: You set country as "Pakistan". After that, you cannot change
// its value to "Canada" because of const.
```

**Output**

```text
Pakistan
```

A `const` array or object can still have its contents changed. The variable itself cannot be assigned a new array or object.

```javascript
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

## 5. Quotation Marks in JavaScript

**Definition:** Quotation marks are symbols used to create string values in JavaScript. A string is text made up of characters, such as a name, message, or sentence.

JavaScript has three ways to write strings:
- **Single quotes:** `' '`
- **Double quotes:** `" "`
- **Backticks (template literals):** Use the backtick character (\`) at both ends of the string.

**Importance:**
- They tell JavaScript that a value is text (a string).
- They let you store names, messages, and sentences in variables.
- Backticks let you insert variables or expressions directly into a string.

### Example 1: Single quotes

```js
let name = 'Ali';
console.log(name);
```
**Output**
```text
Ali
```

### Example 2: Double quotes

```js
let country = "Pakistan";
console.log(country);
```
**Output**
```text
Pakistan
```

### Example 3: Backticks

```js
let name = "Ali";
let age = 16;

console.log(`My name is ${name} and I am ${age} years old.`);
```
**Output**
```text
My name is Ali and I am 16 years old.
```

### Important differences and rules

- Single quotes and double quotes both create normal strings. You can usually use either one.
- Backticks create template literals. They support inserting variables with `${}` and writing strings across multiple lines.
- Use the same type of quote to close the string that you used to open it.
- If your text contains the quote mark used around the string, use the other quote type or escape it with a backslash (`\\`).
- To include a backslash itself in a string, escape it with another backslash (`\\\\`).
- Template literals can contain JavaScript expressions inside `${}`; the expression is evaluated and its result is inserted into the string.

```js
let message = "It's a nice day.";
let quote = 'He said, "Hello!"';
let escaped = 'It\'s JavaScript.';

console.log(message);
console.log(quote);
console.log(escaped);
```
**Output**
```text
It's a nice day.
He said, "Hello!"
It's JavaScript.
```

**Remember:** Double-quoted strings, single-quoted strings, and backtick strings are all strings. Only backtick strings support template-literal features such as `${name}`.

## 6. Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function; script or module scope at the top level | Block; script or module scope at the top level | Block; script or module scope at the top level |
| Reassignment | Allowed | Allowed | Not allowed |
| Same-scope redeclaration | Allowed | Not allowed | Not allowed |
| Hoisted | Yes | Yes | Yes |
| Access before initialization | `undefined` after hoisting | TDZ error | TDZ error |
| Must initialize at declaration | No | No | Yes |

## 7. Variable naming rules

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

## 8. Best practice

- Prefer `const` when you do not need to reassign the variable.
- Use `let` when you need to assign a new value later.
- Avoid `var` in modern code unless you specifically need its behavior.
- Declare variables before using them.

**Related topics:** [Reassignment and Redeclaration](./02-reassignment-and-redeclaration.md), [Scope](./12-scope-global-block-function.md), and [Hoisting](./13-hoisting.md).
