# Scope in JavaScript

**Scope** decides where a variable can be accessed in your code.

## 1. Global Scope

A variable declared outside functions and blocks has global scope. It can be accessed from different parts of the script.

```javascript
let name = "Ali";

function showName() {
    console.log(name);
}

showName();
console.log(name);
```

**Output:**
```
Ali
Ali
```

## 2. Function Scope

A variable declared inside a function can be used inside that function.

```javascript
function greet() {
    let message = "Hello";
    console.log(message);
}

greet();
// console.log(message); // Error: message is not defined
```

**Output:**
```
Hello
```

## 3. Block Scope

A block is code inside curly braces `{}`. Variables declared with `let` and `const` inside a block can only be used inside that block.

```javascript
{
    let age = 16;
    const city = "Quetta";
    console.log(age);
    console.log(city);
}

// age and city cannot be accessed here
```

**Output:**
```
16
Quetta
```

## 4. var vs let and const in a block

`var` is not block-scoped. `let` and `const` are block-scoped.

```javascript
{
    var firstName = "Ali";
    let lastName = "Akbar";
}

console.log(firstName);
// console.log(lastName); // ReferenceError
```

**Output:**
```
Ali
```

## 5. Important rules

- Global variables can be accessed in their available global scope.
- Function-scoped variables are available inside their function.
- `let` and `const` are block-scoped.
- `var` is function-scoped, not block-scoped.
- Inner scopes can access variables from outer scopes, but outer scopes cannot access variables declared only inside inner scopes.

