# Reassignment and Redeclaration in JavaScript

These terms describe two different operations on variables.

## 1. Reassignment

**Reassignment** means giving a new value to a variable that has already been declared.

```javascript
let age = 18;
age = 19;

console.log(age);
```

**Output:**
```
19
```

- `var` allows reassignment.
- `let` allows reassignment.
- `const` does not allow reassignment.

```javascript
const city = "Quetta";
city = "Karachi"; // Error
```

**Output:**
```
TypeError: Assignment to constant variable
```

## 2. Redeclaration

**Redeclaration** means declaring a variable with the same name again in the same scope.

### Using var

You can redeclare a variable declared with `var`.

```javascript
var color = "Red";
var color = "Blue";

console.log(color);
```

**Output:**
```
Blue
```

### Using let

You cannot redeclare a `let` variable in the same scope.

```javascript
let size = "Small";
let size = "Large"; // Error
```

**Output:**
```
SyntaxError: Identifier 'size' has already been declared
```

### Using const

You cannot redeclare a `const` variable in the same scope.

```javascript
const country = "Pakistan";
const country = "India"; // Error
```

**Output:**
```
SyntaxError: Identifier 'country' has already been declared
```

## 3. Reassignment vs. Redeclaration

| Action | `var` | `let` | `const` |
|---|---|---|---|
| Reassignment | Allowed | Allowed | Not allowed |
| Same-scope redeclaration | Allowed | Not allowed | Not allowed |

## 4. Different Blocks Have Different Scopes

You can use the same `let` variable name in a separate block because it has a different scope.

```javascript
let value = 10;

{
    let value = 20;
    console.log(value);
}

console.log(value);
```

**Output:**
```
20
10
```

## 5. Important Rules

- Reassignment changes the value of an existing variable.
- Redeclaration creates another declaration with the same name.
- `var` allows reassignment and same-scope redeclaration.
- `let` allows reassignment but not same-scope redeclaration.
- `const` allows neither reassignment nor same-scope redeclaration.
- A `const` object or array can have its contents changed, but the variable cannot be assigned a completely new object or array.
