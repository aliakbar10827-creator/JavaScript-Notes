# Reassignment and Redeclaration in JavaScript

**Definition:** Reassignment and redeclaration are two different actions performed on variables.

## 1. Reassignment

**Definition:** Reassignment means giving a new value to a variable that has already been declared.

```js
let age = 18;
age = 19;

console.log(age);
```
**Output**
```text
19
```

- `var`: reassignment is allowed.
- `let`: reassignment is allowed.
- `const`: reassignment is not allowed.

```js
const city = "Quetta";
// city = "Karachi"; // TypeError: Assignment to constant variable

console.log(city);
```
**Output**
```text
Quetta
```

## 2. Redeclaration

**Definition:** Redeclaration means declaring another variable with the same name in the same scope.

### var

A `var` variable can be redeclared in the same scope.

```js
var color = "Red";
var color = "Blue";

console.log(color);
```
**Output**
```text
Blue
```

### let

A `let` variable cannot be redeclared in the same scope.

```js
let size = "Small";
// let size = "Large"; // SyntaxError: Identifier has already been declared

console.log(size);
```
**Output**
```text
Small
```

### const

A `const` variable also cannot be redeclared in the same scope.

```js
const country = "Pakistan";
// const country = "India"; // SyntaxError: Identifier has already been declared

console.log(country);
```
**Output**
```text
Pakistan
```

## 3. Reassignment vs redeclaration

| Action | `var` | `let` | `const` |
|---|---|---|---|
| Reassignment | Allowed | Allowed | Not allowed |
| Same-scope redeclaration | Allowed | Not allowed | Not allowed |

## 4. Same name in a different block

A `let` or `const` variable can use the same name in a separate nested block because that block has its own scope.

```js
let value = 10;

{
  let value = 20;
  console.log(value);
}

console.log(value);
```
**Output**
```text
20
10
```

## 5. Important rules

- Reassignment changes the value of an existing variable.
- Redeclaration creates another declaration with the same name.
- `var` allows reassignment and same-scope redeclaration.
- `let` allows reassignment but not same-scope redeclaration.
- `const` allows neither reassignment nor same-scope redeclaration.
- A `const` object's properties or array elements can still be changed; the variable binding itself cannot be reassigned.
