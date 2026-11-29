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

## How to avoid TDZ errors

Declare variables near the place where they are first needed, and initialize `let` and `const` variables before reading them.

```js
// console.log(price); // ReferenceError
let price = 500;

console.log(price); // 500
```

The TDZ applies to each block scope. A variable declared in an inner block can shadow an outer variable, and the inner variable's TDZ can affect access inside that block.

```js
const item = "book";

{
  // console.log(item); // ReferenceError: inner item is still in its TDZ
  let item = "pen";
  console.log(item); // "pen"
}
```

The TDZ is a runtime behavior for lexical declarations; it is not the same as a variable being assigned the value `undefined`.