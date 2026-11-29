# 1. Variables in JavaScript: `var`, `let`, and `const`

A variable is a named place used to store a value so a program can use it later.

## 1.1 `var`
`var` is the older way to declare variables. It is function-scoped (or global-scoped when declared outside a function), can be reassigned, and can be redeclared in the same scope.

```js
var name = "Ali";
name = "Ahmed";
var name = "Sara";

console.log(name); // Sara
```

## 1.2 `let`
`let` is block-scoped. It can be reassigned, but it cannot be redeclared in the same scope.

```js
let age = 20;
age = 21;

console.log(age); // 21
```

## 1.3 `const`
`const` is block-scoped and cannot be reassigned or redeclared in the same scope. It must be initialized when declared.

```js
const country = "Pakistan";
console.log(country);

// country = "Canada"; // TypeError
```

A `const` object or array can still have its contents changed; the variable binding itself cannot be reassigned.

```js
const user = { name: "Ali" };
user.name = "Ahmed"; // Allowed

const numbers = [1, 2];
numbers.push(3); // Allowed
```

## 1.4 Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function/global | Block | Block |
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| Hoisted | Yes | Yes | Yes |
| Early access | `undefined` after declaration is hoisted | TDZ error | TDZ error |
| Must initialize immediately | No | No | Yes |

## 1.5 Best practice
- Prefer `const` when the variable will not be reassigned.
- Use `let` when reassignment is needed.
- Avoid `var` in modern JavaScript unless you specifically need its behavior.
