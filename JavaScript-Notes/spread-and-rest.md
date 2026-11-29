# Spread and Rest Syntax in JavaScript

Both spread and rest syntax use three dots (`...`), but they do different jobs.

## 1. Spread Syntax

**Spread syntax** expands the items of an array or the properties of an object.

### Spread with arrays

```javascript
const numbers = [1, 2, 3];
const moreNumbers = [...numbers, 4, 5];

console.log(moreNumbers);
```

**Output:**
```
[1, 2, 3, 4, 5]
```

### Copying an array

```javascript
const fruits = ["Apple", "Mango"];
const copy = [...fruits];

console.log(copy);
```

**Output:**
```
["Apple", "Mango"]
```

### Spread with objects

```javascript
const user = { name: "Ali", age: 16 };
const updatedUser = { ...user, city: "Quetta" };

console.log(updatedUser);
```

**Output:**
```
{ name: "Ali", age: 16, city: "Quetta" }
```

## 2. Rest Syntax

**Rest syntax** collects multiple values into one array. It is commonly used in function parameters.

```javascript
function addNumbers(...numbers) {
    console.log(numbers);
}

addNumbers(10, 20, 30);
```

**Output:**
```
[10, 20, 30]
```

### Rest with other parameters

```javascript
function showNames(firstName, ...otherNames) {
    console.log(firstName);
    console.log(otherNames);
}

showNames("Ali", "Ahmed", "Sara", "Usman");
```

**Output:**
```
Ali
["Ahmed", "Sara", "Usman"]
```

## 3. Spread vs Rest

| Spread | Rest |
|---|---|
| Expands values | Collects values |
| Uses values from an array or object | Collects remaining values |
| Often used when calling functions or copying arrays | Often used in function parameters or destructuring |

## 4. Important rules

- Both use three dots: `...`.
- Spread expands; rest collects.
- Rest parameters must be the last parameter in a function.
- Spread can make a shallow copy of an array or object, not a deep copy.

