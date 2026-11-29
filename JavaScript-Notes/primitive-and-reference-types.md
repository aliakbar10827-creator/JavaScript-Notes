# 7. Primitive and Reference Data Types

JavaScript values are divided into two main groups: **primitive values** and **reference values (objects)**.

## 7.1 Primitive Data Types

Primitive values are simple values. They are immutable, which means the value itself cannot be changed.

JavaScript has 7 primitive data types:

| Type | Example |
|---|---|
| `string` | `"Ali"` |
| `number` | `20` |
| `bigint` | `123n` |
| `boolean` | `true` or `false` |
| `undefined` | `undefined` |
| `symbol` | `Symbol("id")` |
| `null` | `null` |

**Example:**

```js
let name = "Ali";
let age = 16;
let isStudent = true;
let emptyValue = null;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isStudent);
console.log(typeof emptyValue);
```

**Output:**
```
string
number
boolean
object
```

**Important:** `typeof null` returns `"object"` because of an old JavaScript behavior. However, `null` is a primitive data type.

## 7.2 Reference Data Types

Reference values are objects. They can store collections of data or more complex information.

Common examples include:
- Objects
- Arrays
- Functions
- Dates
- Maps and Sets

**Example:**

```js
let person = {
    name: "Ali",
    age: 16
};

let colors = ["Red", "Blue"];

console.log(person.name);
console.log(colors[0]);
```

**Output:**
```
Ali
Red
```

## 7.3 Copying Primitive Values

When you copy a primitive value into another variable, the value is copied separately. Changing one variable does not change the other.

**Example:**

```js
let a = 10;
let b = a;

b = 20;

console.log(a);
console.log(b);
```

**Output:**
```
10
20
```

**Explanation:** Changing `b` does not affect `a` because each variable has its own primitive value.

## 7.4 Copying Reference Values

When you assign an object to another variable, the reference to the same object is copied. Both variables point to the same object.

**Example:**

```js
let first = {
    score: 10
};

let second = first;

second.score = 50;

console.log(first.score);
console.log(second.score);
```

**Output:**
```
50
50
```

**Explanation:** Both variables refer to the same object, so changing the object through one variable is visible through the other.

## 7.5 Comparing Primitive and Reference Values

Primitive values are compared by their values. Objects are compared by their identity (whether they are the same object).

**Example:**

```js
console.log(10 === 10);
console.log({} === {});

let one = { id: 1 };
let two = one;

console.log(one === two);
```

**Output:**
```
true
false
true
```

**Explanation:**
- Two equal primitive values compare as equal.
- Two separately created objects are different objects.
- Two variables referring to the same object compare as equal.

## 7.6 Shallow Copy

A shallow copy creates a new top-level object or array, but nested objects inside it are still shared.

**Example:**

```js
let original = {
    profile: {
        city: "Quetta"
    }
};

let copy = { ...original };

copy.profile.city = "Lahore";

console.log(original.profile.city);
console.log(copy.profile.city);
```

**Output:**
```
Lahore
Lahore
```

**Explanation:** The outer objects are different, but both contain a reference to the same nested `profile` object.

## 7.7 Objects Passed to Functions

JavaScript passes arguments by value. When an object is passed to a function, the copied value is a reference to the same object. The function can change the object's properties.

**Example:**

```js
function changeName(person) {
    person.name = "Sara";
}

let user = {
    name: "Ali"
};

changeName(user);

console.log(user.name);
```

**Output:**
```
Sara
```

## Important Differences

| Primitive Values | Reference Values |
|---|---|
| Store simple values | Objects can store collections of data |
| Copied as separate values | The reference is copied |
| Compared by value | Compared by object identity |
| Primitive values are immutable | Objects can be changed (mutated) |

## Important Points

- JavaScript has 7 primitive data types.
- Arrays and functions are also objects in JavaScript.
- Primitive values are copied separately.
- Assigning an object to another variable copies its reference.
- `const` prevents reassignment of a variable, but it does not make an object's properties unchangeable.
- A shallow copy does not create independent copies of nested objects.
