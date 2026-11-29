# Strings in JavaScript

**Definition:** A string is a sequence of characters used to represent text. Strings can be written with single quotes, double quotes, or backticks.

## 1. Creating strings

```js
const first = "Hello";
const second = 'JavaScript';
const third = `Welcome`;

console.log(first);
console.log(second);
console.log(third);
```
**Output**
```text
Hello
JavaScript
Welcome
```

## 2. String length and accessing characters

Strings use zero-based indexes. The `length` property counts the characters.

```js
const word = "Hello";

console.log(word.length);
console.log(word[0]);
console.log(word[4]);
```
**Output**
```text
5
H
o
```

## 3. Changing letter case

```js
const message = "Hello JavaScript";

console.log(message.toUpperCase());
console.log(message.toLowerCase());
```
**Output**
```text
HELLO JAVASCRIPT
hello javascript
```

## 4. Removing extra spaces

`trim()` removes whitespace from the beginning and end of a string.

```js
const text = "   Hello Ali   ";

console.log(text.trim());
```
**Output**
```text
Hello Ali
```

## 5. Finding text

- `includes()` checks whether text is present.
- `indexOf()` returns the first matching index or `-1`.
- `startsWith()` checks the beginning.
- `endsWith()` checks the ending.

```js
const sentence = "I am learning JavaScript";

console.log(sentence.includes("JavaScript"));
console.log(sentence.indexOf("learning"));
console.log(sentence.startsWith("I am"));
console.log(sentence.endsWith("JavaScript"));
```
**Output**
```text
true
5
true
true
```

## 6. slice()

`slice(start, end)` extracts part of a string. The end index is not included. It returns a new string and does not change the original.

```js
const sentence = "I am learning JavaScript";

console.log(sentence.slice(5, 13));
console.log(sentence);
```
**Output**
```text
learning
I am learning JavaScript
```

## 7. replace() and replaceAll()

`replace()` replaces the first match. `replaceAll()` replaces every match.

```js
const message = "cat and cat";

console.log(message.replace("cat", "dog"));
console.log(message.replaceAll("cat", "dog"));
```
**Output**
```text
dog and cat
dog and dog
```

## 8. split()

`split(separator)` divides a string into an array.

```js
const fruits = "Apple,Mango,Banana";

console.log(fruits.split(","));
```
**Output**
```text
["Apple", "Mango", "Banana"]
```

## 9. Strings are immutable

String methods return new strings. They do not change the original string.

```js
let name = "ali";
name.toUpperCase();

console.log(name);
name = name.toUpperCase();
console.log(name);
```
**Output**
```text
ali
ALI
```

## Important rules

- String indexes start at 0.
- `length` counts characters.
- Strings are immutable.
- `slice()` does not include its ending index.
- Use backticks for template literals and interpolation; see [Template Literals](./08-template-literals.md).
