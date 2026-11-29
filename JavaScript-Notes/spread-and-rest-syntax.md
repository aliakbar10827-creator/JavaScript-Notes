# 16. Spread and Rest Syntax

Both use `...`, but their purpose depends on where they appear.

## 16.1 Spread syntax

Spread expands an iterable or object into individual elements or properties.

### Arrays

```js
const first = [1, 2];
const second = [3, 4];

const combined = [...first, ...second];
console.log(combined); // [1, 2, 3, 4]
```

### Objects

```js
const user = { name: "Ali" };
const updatedUser = { ...user, age: 16 };

console.log(updatedUser);
```

Spread makes a shallow copy, not a deep copy.

## 16.2 Rest parameters

Rest collects remaining function arguments into an array.

```js
function sum(...numbers) {
  return numbers.reduce((total, number) => total + number, 0);
}

console.log(sum(1, 2, 3)); // 6
```

## 16.3 Rest in destructuring

```js
const [first, ...others] = [10, 20, 30, 40];

console.log(first);  // 10
console.log(others); // [20, 30, 40]
```

## 16.4 Difference

- Spread expands values.
- Rest collects remaining values.

## 16.5 Spread with function calls

Spread can pass array elements as separate function arguments.

```js
const scores = [75, 88, 92];

console.log(Math.max(...scores)); // 92
```

## 16.6 Rest in object destructuring

```js
const student = { name: "Ali", age: 16, city: "Quetta" };
const { name, ...otherDetails } = student;

console.log(name); // "Ali"
console.log(otherDetails); // { age: 16, city: "Quetta" }
```

A rest parameter in a function must be the last parameter. Spread expands values; rest collects remaining values.
