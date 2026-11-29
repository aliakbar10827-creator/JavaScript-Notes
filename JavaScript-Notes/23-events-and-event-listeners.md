# Events and Event Listeners in JavaScript

**Definition:** An event is an action or occurrence in a webpage, such as a click, key press, input change, or form submission. An event listener waits for an event and runs a function when it happens.

> These examples need matching HTML elements in the page.

## 1. addEventListener()

**Definition:** `addEventListener()` attaches a function to an element so the function runs when the chosen event occurs.

**Syntax**
```js
element.addEventListener("eventName", callback);
```

**HTML**
```html
<button id="myButton">Click me</button>
```

**JavaScript**
```js
const button = document.querySelector("#myButton");

button.addEventListener("click", function () {
  console.log("Button clicked");
});
```
**Output after clicking the button**
```text
Button clicked
```

## 2. Event object

The browser passes an event object to the listener. It contains information about the event.

```js
document.addEventListener("click", function (event) {
  console.log(event.type);
  console.log(event.target);
});
```
**Output when a button is clicked:** The console shows `click` and the HTML element that was clicked. The exact element output depends on the page.

- `event.type` gives the event name.
- `event.target` is the element where the event started.
- `event.currentTarget` is the element whose listener is currently running.

## 3. Common events

| Event | Meaning |
|---|---|
| `click` | An element is clicked |
| `input` | An input's value changes while typing |
| `change` | A value change is committed |
| `submit` | A form is submitted |
| `keydown` | A key is pressed down |
| `keyup` | A key is released |
| `mouseover` | Pointer moves over an element |
| `DOMContentLoaded` | HTML has been parsed |

**Example: input event**

**HTML**
```html
<input id="nameInput" type="text">
```

**JavaScript**
```js
const input = document.querySelector("#nameInput");

input.addEventListener("input", function () {
  console.log(input.value);
});
```
**Output if you type Ali:** The console shows the current value as it changes, for example `A`, then `Al`, then `Ali`.

## 4. preventDefault()

**Definition:** `event.preventDefault()` stops the browser's default action for an event when that action is cancelable.

**HTML**
```html
<form id="myForm">
  <button type="submit">Submit</button>
</form>
```

**JavaScript**
```js
const form = document.querySelector("#myForm");

form.addEventListener("submit", function (event) {
  event.preventDefault();
  console.log("Form handled with JavaScript");
});
```
**Output after submitting**
```text
Form handled with JavaScript
```

## 5. Event bubbling

**Definition:** Event bubbling means an event starts at the target element and then travels up through its parent elements.

**HTML**
```html
<ul id="fruits">
  <li>Apple</li>
  <li>Mango</li>
</ul>
```

**JavaScript**
```js
document.querySelector("#fruits").addEventListener("click", function (event) {
  if (event.target.matches("li")) {
    console.log("Clicked:", event.target.textContent);
  }
});
```
**Output if Apple is clicked**
```text
Clicked: Apple
```

This technique is called event delegation: one parent listener handles events from matching child elements.

## 6. Removing an event listener

**Definition:** `removeEventListener()` removes a listener that was previously added with the same event type and function reference.

```js
const button = document.querySelector("button");

function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick);
```
**Output:** Nothing is printed when the button is clicked after the listener is removed.

**Important:** Use the same function reference and matching options when removing a listener. Creating a new anonymous function does not refer to the original listener.

## 7. target vs currentTarget

```js
document.querySelector("ul").addEventListener("click", function (event) {
  console.log("Target:", event.target.tagName);
  console.log("Current:", event.currentTarget.tagName);
});
```
**Output if an li inside the ul is clicked**
```text
Target: LI
Current: UL
```

## Important rules

- The listener function runs when the event occurs.
- Use `addEventListener()` instead of writing event-handler code into HTML.
- `event.target` and `event.currentTarget` can be different.
- `preventDefault()` stops a default action; it does not stop event bubbling.
- `stopPropagation()` stops further propagation, but should be used only when needed.
