# Primitive and Reference Types in JavaScript

**Definition:** JavaScript values are commonly grouped into primitive values and objects (reference values). This difference affects copying, comparison, and mutation.

## 1. Primitive data types

A primitive is a simple value that is not an object. Primitive values are immutable: the value itself cannot be changed.

JavaScript has seven primitive types:

| Type | Example |
|---|---|
| String | `"Ali"` |
| Number | `16`, `3.5` |
| BigInt | `123n` |
| Boolean | `true`, `false` |
| Undefined | `undefined` |
| Symbol | `Symbol("id")` |
| Null | `null` |

```js
const name = "Ali";
const age = 16;
const isStudent = true;
const emptyValue = null;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isStudent);
console.log(typeof emptyValue);
```
**Output**
```text
string
number
boolean
object
```

**Important:** `typeof null` returns `"object"` because of a historical JavaScript behavior. `null` is still a primitive value.

## 2. Reference values (objects)

Objects can group properties and values. Arrays, functions, and dates are also objects in JavaScript.

```js
const person = {
  name: "Ali",
  age: 16
};

const colors = ["Red", "Blue"];

console.log(person.name);
console.log(colors[0]);
console.log(typeof person);
console.log(typeof colors);
console.log(typeof function () {});
```
**Output**
```text
Ali
Red
object
object
function
```

Functions are callable objects, although `typeof` reports `"function"`.

## 3. Copying primitive values

When a primitive is assigned to another variable, its value is copied. Reassigning one variable does not change the other.

```js
let a = 10;
let b = a;

b = 20;

console.log(a);
console.log(b);
```
**Output**
```text
10
20
```

## 4. Copying an object reference

When an object is assigned to another variable, the reference is copied. Both variables can access the same object.

```js
const first = { score: 10 };
const second = first;

second.score = 50;

console.log(first.score);
console.log(second.score);
```
**Output**
```text
50
50
```

## 5. Comparing values

Primitive values are compared by value. Objects are compared by identity: two different objects are not equal, even if their properties look the same.

```js
console.log(10 === 10);
console.log({} === {});

const one = { id: 1 };
const two = one;

console.log(one === two);
```
**Output**
```text
true
false
true
```

## 6. Shallow copies

A shallow copy creates a new outer array or object, but nested objects are still shared.

```js
const original = {
  profile: { city: "Quetta" }
};

const copy = { ...original };
copy.profile.city = "Lahore";

console.log(original.profile.city);
console.log(copy.profile.city);
```
**Output**
```text
Lahore
Lahore
```

The outer objects are different, but their `profile` property refers to the same nested object.

## 7. Objects passed to functions

JavaScript passes all arguments by value. When an object is passed, the copied value is a reference to the same object. A function can mutate that object, but reassigning its local parameter does not replace the caller's variable.

```js
function changeName(person) {
  person.name = "Sara";
}

const user = { name: "Ali" };
changeName(user);

console.log(user.name);
```
**Output**
```text
Sara
```

## Comparison

| Primitive values | Objects |
|---|---|
| Simple, non-object values | Can contain properties and methods |
| Immutable values | Can usually be mutated |
| Copied as values | Reference value is copied |
| Compared by value | Compared by identity |

## Important rules

- JavaScript has seven primitive types.
- Arrays and functions are objects; functions are callable.
- `const` prevents reassignment of a variable binding, not mutation of an object.
- A shallow copy does not make nested objects independent.
- Two separately created objects are not strictly equal, even if their contents match.
