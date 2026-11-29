# 4. Temporal Dead Zone (TDZ)

The Temporal Dead Zone is the period between entering a scope and the point where a `let` or `const` declaration is initialized.

Accessing the variable during this period causes a `ReferenceError`.

```js
{
  // console.log(city); // ReferenceError: Cannot access before initialization
  let city = "Quetta";
  console.log(city); // Quetta
}
```

## 4.1 TDZ with `const`

```js
{
  // console.log(rate); // ReferenceError
  const rate = 5;
  console.log(rate); // 5
}
```

## 4.2 TDZ compared with `var`
A `var` declaration is initialized with `undefined` when its scope is set up, so reading it before its assignment gives `undefined`.

```js
console.log(firstName); // undefined
var firstName = "Ali";
```

A `let` or `const` variable cannot be accessed before initialization:

```js
// console.log(age); // ReferenceError
let age = 20;
```

## Important points
- TDZ applies to `let` and `const`.
- The TDZ starts when the scope is entered, not simply at the line before the declaration.
- The variable becomes usable after its declaration is evaluated.
- `var` does not have this TDZ behavior.
