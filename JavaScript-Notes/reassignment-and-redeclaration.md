# 3. Reassignment and Redeclaration

These terms describe two different operations on variables.

## 3.1 Reassignment
Reassignment means giving an already-declared variable a new value.

```js
let age = 18;
age = 19;

console.log(age); // 19
```

`var` and `let` allow reassignment. A `const` binding does not.

```js
const city = "Quetta";
// city = "Karachi"; // TypeError: Assignment to constant variable
```

## 3.2 Redeclaration
Redeclaration means declaring a variable with the same name again in the same scope.

```js
var color = "red";
var color = "blue"; // Allowed

let size = "small";
// let size = "large"; // SyntaxError in the same scope
```

`const` also cannot be redeclared in the same scope.

## 3.3 Comparison

| Action | `var` | `let` | `const` |
|---|---|---|---|
| Reassignment | Allowed | Allowed | Not allowed |
| Same-scope redeclaration | Allowed | Not allowed | Not allowed |

## 3.4 Different blocks are different scopes
A `let` or `const` name can be declared again in a separate block.

```js
let value = 10;

{
  let value = 20;
  console.log(value); // 20
}

console.log(value); // 10
```

Remember: reassignment changes a value; redeclaration creates another declaration.
