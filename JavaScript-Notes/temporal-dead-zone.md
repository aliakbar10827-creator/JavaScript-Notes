# Temporal Dead Zone (TDZ) in JavaScript

**Temporal Dead Zone (TDZ)** is the time between entering a scope and initializing a `let` or `const` variable.

If you try to use the variable during this time, JavaScript gives a `ReferenceError`.

## 1. TDZ with let

```javascript
{
    // console.log(city); // ReferenceError
    let city = "Quetta";
    console.log(city);
}
```

**Output:**
```
Quetta
```

The first line is commented out because running it would stop the program with an error.

## 2. TDZ with const

```javascript
{
    // console.log(rate); // ReferenceError
    const rate = 5;
    console.log(rate);
}
```

**Output:**
```
5
```

## 3. TDZ compared with var

A `var` variable is initialized with `undefined` before its assignment. `let` and `const` cannot be accessed before initialization.

```javascript
console.log(firstName);
var firstName = "Ali";
```

**Output:**
```
undefined
```

## 4. Important rules

- TDZ applies to `let` and `const`.
- TDZ starts when the scope is entered.
- The variable becomes usable after its declaration is initialized.
- `var` does not have this TDZ behavior.
- Declare and initialize variables before using them.

