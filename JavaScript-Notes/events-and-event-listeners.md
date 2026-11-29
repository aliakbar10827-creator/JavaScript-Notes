# 26. Events and Event Listeners

**Short definition:** An event is something that happens on a webpage, such as clicking a button or typing in a box. An event listener waits for that event and runs code when it happens.

**Important information:**
- An event can happen when a user clicks, types, moves the mouse, or submits a form.
- `addEventListener()` is used to listen for events.
- The function inside the event listener runs when the event happens.

## 26.1 `addEventListener()`

**Definition:** `addEventListener()` tells JavaScript to run a function when a specific event happens on an element.

**Syntax:**

```js
element.addEventListener("event", function () {
  // code to run
});
```

**Example:**

```js
const button = document.querySelector("button");

button.addEventListener("click", function () {
  console.log("Button clicked");
});
```

**Output (when the button is clicked):**

```text
Button clicked
```

## 26.2 Event object

**Definition:** The event object contains information about the event, such as which element was clicked.

**Example:**

```js
document.addEventListener("click", function (event) {
  console.log(event.target);
});
```

**Output (if you click a button):**

```html
<button>Click me</button>
```

**Explanation:** `event.target` tells you which element started the event. The exact output depends on which element you click.

## 26.3 Common events

**Definition:** Event names tell JavaScript what kind of action to listen for.

| Event | Meaning |
|---|---|
| `click` | When an element is clicked |
| `input` | When the value of an input changes while typing |
| `change` | When a value is changed and committed |
| `submit` | When a form is submitted |
| `keydown` | When a key is pressed down |
| `keyup` | When a key is released |
| `mouseover` | When the mouse moves over an element |
| `DOMContentLoaded` | When the HTML document has been loaded and parsed |

**Example:**

```js
const input = document.querySelector("input");

input.addEventListener("input", function () {
  console.log(input.value);
});
```

**Output (if you type `Ali`):**

```text
A
Al
Ali
```

**Explanation:** The `input` event runs as the value changes while you type.

## 26.4 Preventing default behavior

**Definition:** `event.preventDefault()` stops the browser's normal action for an event.

**Example:**

```js
const form = document.querySelector("form");

form.addEventListener("submit", function (event) {
  event.preventDefault();
  console.log("Form handled with JavaScript");
});
```

**Output (when the form is submitted):**

```text
Form handled with JavaScript
```

**Explanation:** The form's normal submission is stopped, so JavaScript can handle it instead.

## 26.5 Event bubbling

**Definition:** Event bubbling means an event starts on the element where it happened and then moves up to its parent elements.

**Example:**

```js
document.querySelector("ul").addEventListener("click", function (event) {
  if (event.target.matches("li")) {
    console.log("Clicked:", event.target.textContent);
  }
});
```

**Output (if you click an `li` containing `Apple`):**

```text
Clicked: Apple
```

**Explanation:** The click reaches the `ul` parent, where its event listener checks whether the clicked element is an `li`.

## 26.6 Removing an event listener

**Definition:** `removeEventListener()` stops a previously added event listener from listening for an event.

**Example:**

```js
const button = document.querySelector("button");

function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick);
```

**Output:** No output. The listener is removed before the button is clicked, so clicking the button will not print `Clicked`.

**Important information:** Use the same function name when adding and removing an event listener. An anonymous function cannot be removed this way unless you saved a reference to it.

## 26.7 Event target and current target

**Definition:** These properties tell you which element started the event and which element's listener is running.

- `event.target`: The element where the event first happened.
- `event.currentTarget`: The element that has the event listener currently running.

**Example:**

```js
document.querySelector("ul").addEventListener("click", function (event) {
  console.log(event.target);
  console.log(event.currentTarget);
});
```

**Output (if you click an `li` inside the `ul`):**

```html
<li>Apple</li>
<ul>
  <li>Apple</li>
</ul>
```

**Explanation:**
- `event.target` is the clicked `li` element.
- `event.currentTarget` is the `ul` element because its listener is running.

**Important rule:** The output depends on the HTML elements in your webpage and on which element triggers the event.
