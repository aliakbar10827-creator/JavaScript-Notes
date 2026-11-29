# 17. Template Literals

Template literals use backticks (`` ` ``) and allow interpolation and multi-line strings.

## 17.1 String interpolation

```js
const name = "Ali";
const age = 16;

console.log(`My name is ${name} and I am ${age}.`);
```

## 17.2 Expressions

```js
const a = 10;
const b = 5;

console.log(`Total: ${a + b}`); // Total: 15
```

## 17.3 Multi-line strings

```js
const message = `Hello,
Welcome to JavaScript.
Keep learning!`;

console.log(message);
```

Template literals are useful for readable strings that include variables or expressions.
