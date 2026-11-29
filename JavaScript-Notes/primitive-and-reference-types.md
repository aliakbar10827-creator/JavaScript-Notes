# 7. Primitive and Reference Data Types

JavaScript values are commonly explained as primitive values and objects (reference values).

## 7.1 Primitive types
Primitive values are immutable values. The primitive types are:

- `string`
- `number`
- `bigint`
- `boolean`
- `undefined`
- `symbol`
- `null`

```js
let name = "Ali";
let age = 20;
let isStudent = true;
let emptyValue = null;

console.log(typeof name);       // string
console.log(typeof age);        // number
console.log(typeof isStudent);  // boolean
console.log(typeof emptyValue); // object (historic JavaScript behavior)
```

`typeof null` returning `"object"` is a long-standing language quirk; `null` is a primitive value.

## 7.2 Reference values (objects)
Objects are values that can contain properties. Common examples include:

- Objects
- Arrays
- Functions
- Dates
- Maps and Sets

```js
const person = { name: "Ali", age: 20 };
const colors = ["red", "blue"];

console.log(person.name); // Ali
console.log(colors[0]);   // red
```

## 7.3 Copying primitive values
A primitive value is copied as a value.

```js
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

Changing `b` does not change `a`.

## 7.4 Copying object references
When an object is assigned to another variable, both variables refer to the same object.

```js
const first = { score: 10 };
const second = first;

second.score = 50;

console.log(first.score); // 50
console.log(second.score); // 50
```

## 7.5 Comparing objects
Objects are compared by identity, not by checking whether their contents look the same.

```js
console.log({} === {}); // false

const one = { id: 1 };
const two = one;

console.log(one === two); // true
```

## Important
- Primitive values are immutable.
- Objects can be mutated.
- Assigning an object to another variable copies the reference, not a separate object.
- `const` prevents reassignment of the binding, not mutation of an object.

## 7.6 Shallow copies

Spread syntax can make a shallow copy of an array or object. The top-level container is new, but nested objects are still shared references.

```js
const original = { profile: { city: "Quetta" } };
const copy = { ...original };

copy.profile.city = "Lahore";

console.log(original.profile.city); // "Lahore"
```

For independent nested data, use an appropriate deep-copy approach. `structuredClone()` supports many common data types in modern environments, but it does not clone every possible JavaScript value.

## 7.7 Objects passed to functions

JavaScript passes arguments by value. When an object is passed to a function, the copied value is a reference to the same object. The function can mutate that object, but reassigning its parameter does not reassign the caller's variable.
