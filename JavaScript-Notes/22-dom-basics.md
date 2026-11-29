# DOM Basics in JavaScript

**Definition:** DOM means Document Object Model. The browser represents an HTML page as a tree of objects. JavaScript can use the DOM to find, read, change, add, or remove webpage elements.

> These examples run in a browser page, not in a plain Node.js terminal.

## 1. Selecting elements

- `document.getElementById()` finds an element by its id.
- `document.querySelector()` finds the first element matching a CSS selector.
- `document.querySelectorAll()` finds all matching elements and returns a NodeList.

**HTML**
```html
<h1 id="title">Hello</h1>
<p class="message">Welcome</p>
<p class="message">Keep learning</p>
```

**JavaScript**
```js
const title = document.getElementById("title");
const firstMessage = document.querySelector(".message");
const allMessages = document.querySelectorAll(".message");

console.log(title.textContent);
console.log(firstMessage.textContent);
console.log(allMessages.length);
```
**Output**
```text
Hello
Welcome
2
```

## 2. Changing text and HTML

- `textContent` reads or changes text.
- `innerHTML` reads or changes HTML markup. Do not put untrusted user input into `innerHTML`, because it can create security problems.

```js
const title = document.querySelector("#title");
title.textContent = "JavaScript is fun";

console.log(title.textContent);
```
**Output**
```text
JavaScript is fun
```

## 3. Changing styles

```js
const title = document.querySelector("#title");
title.style.color = "blue";
title.style.fontSize = "30px";
```
**Output:** The selected heading appears blue and uses a 30-pixel font size. There is no console output.

## 4. Working with classes

`classList` lets you add, remove, toggle, and check CSS classes.

```js
const title = document.querySelector("#title");

title.classList.add("active");
console.log(title.classList.contains("active"));

title.classList.remove("active");
console.log(title.classList.contains("active"));
```
**Output**
```text
true
false
```

## 5. Creating and adding an element

```js
const item = document.createElement("li");
item.textContent = "JavaScript";

document.querySelector("#list").append(item);
```

**HTML needed**
```html
<ul id="list"></ul>
```
**Output:** The page displays a list item containing `JavaScript`. There is no console output.

## 6. Removing an element

```js
const message = document.querySelector(".message");
message.remove();
```
**Output:** The selected paragraph is removed from the page.

## Important rules

- The DOM is the browser's object representation of the HTML document.
- `querySelector()` returns the first matching element or `null`.
- `querySelectorAll()` returns a NodeList of matching elements.
- Make sure the HTML element exists before selecting it.
- Use `textContent` for plain text; avoid inserting untrusted input with `innerHTML`.
- See [Events and Event Listeners](./23-events-and-event-listeners.md) to respond to user actions.
