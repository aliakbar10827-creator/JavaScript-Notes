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

## 17.4 Tagged template literals

A tagged template calls a function with the literal text parts and interpolated values as arguments.

```js
function showParts(strings, name, score) {
  console.log(strings[0]); // "Student "
  console.log(name);       // "Ali"
  console.log(strings[1]); // " scored "
  console.log(score);      // 90
}

showParts`Student ${"Ali"} scored ${90}`;
```

## 17.5 When to use template literals

Use template literals when a string includes variables, expressions, or multiple lines. They often make the result easier to read than joining strings with `+`.
