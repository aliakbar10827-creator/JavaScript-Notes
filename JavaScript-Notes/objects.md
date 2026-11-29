# Objects in JavaScript

**Definition:** An object is a collection of related data stored as key-value pairs. A key is also called a property name.

## 1. Creating an object

```js
const person = {
  name: "Ali",
  age: 16,
  city: "Quetta"
};

console.log(person);
```
**Output**
```text
{ name: "Ali", age: 16, city: "Quetta" }
```

## 2. Accessing properties

Use dot notation or bracket notation to read a property.

```js
const person = { name: "Ali", age: 16 };

console.log(person.name);
console.log(person["age"]);
```
**Output**
```text
Ali
16
```

Use bracket notation when the property name is stored in a variable or contains characters that cannot be used with dot notation.

```js
const property = "name";
const person = { name: "Ali" };

console.log(person[property]);
```
**Output**
```text
Ali
```

## 3. Adding, updating, and deleting properties

```js
const student = { name: "Ali" };

student.age = 16;
student.name = "Ahmed";
delete student.age;

console.log(student);
```
**Output**
```text
{ name: "Ahmed" }
```

## 4. Methods

A method is a function stored as an object property.

```js
const user = {
  name: "Ali",
  greet() {
    console.log(`Hello, I am ${this.name}`);
  }
};

user.greet();
```
**Output**
```text
Hello, I am Ali
```

## 5. Checking properties

- `"key" in object` checks whether the property exists on the object or its prototype chain.
- `Object.hasOwn(object, "key")` checks whether it is the object's own property.

```js
const user = { name: "Ali" };

console.log("name" in user);
console.log(Object.hasOwn(user, "name"));
console.log(Object.hasOwn(user, "age"));
```
**Output**
```text
true
true
false
```

## 6. Object.keys(), Object.values(), Object.entries()

These methods return arrays containing an object's own enumerable string-keyed properties.

```js
const user = { name: "Ali", age: 16 };

console.log(Object.keys(user));
console.log(Object.values(user));
console.log(Object.entries(user));
```
**Output**
```text
["name", "age"]
["Ali", 16]
[["name", "Ali"], ["age", 16]]
```

## 7. Looping through an object

```js
const person = { name: "Ali", age: 16 };

for (const key in person) {
  console.log(key, person[key]);
}
```
**Output**
```text
name Ali
age 16
```

## 8. Object references and const

An object declared with `const` can have its properties changed, but the variable cannot be assigned a completely different object.

```js
const user = { name: "Ali" };
user.name = "Sara";

console.log(user.name);
```
**Output**
```text
Sara
```

## Important rules

- Objects store information as key-value pairs.
- Use dot or bracket notation to access properties.
- Methods are functions stored in objects.
- Objects are reference values.
- `const` prevents reassignment of the object variable, not changes to its properties.
