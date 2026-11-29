# Template Literals in JavaScript

**Template literals** are strings written with backticks (` `). They let you add variables and expressions inside a string using `${}`.

## 1. Adding variables

```javascript
const name = "Ali";
const age = 16;

console.log(`My name is ${name} and I am ${age} years old.`);
```

**Output:**
```
My name is Ali and I am 16 years old.
```

## 2. Adding expressions

You can write calculations inside `${}`.

```javascript
const a = 10;
const b = 5;

console.log(`Total: ${a + b}`);
```

**Output:**
```
Total: 15
```

## 3. Multi-line strings

Template literals allow strings to continue on multiple lines.

```javascript
const message = `Hello,
Welcome to JavaScript.
Keep learning!`;

console.log(message);
```

**Output:**
```
Hello,
Welcome to JavaScript.
Keep learning!
```

## 4. Important rules

- Use backticks, not single or double quotes.
- Use `${}` to insert variables or expressions.
- You can write multi-line strings easily.
- Normal quotes do not support this interpolation syntax.

