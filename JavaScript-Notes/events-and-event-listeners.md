# 26. Events and Event Listeners

An event is an action or occurrence detected by the browser, such as a click, key press, or form submission.

## 26.1 `addEventListener()`

```js
const button = document.querySelector("button");

button.addEventListener("click", function () {
  console.log("Button clicked");
});
```

## 26.2 Event object

The browser passes an event object to the listener.

```js
document.addEventListener("click", function (event) {
  console.log(event.target);
});
```

## 26.3 Common events

- `click`
- `input`
- `change`
- `submit`
- `keydown`
- `keyup`
- `mouseover`
- `DOMContentLoaded`

## 26.4 Preventing default behavior

```js
const form = document.querySelector("form");

form.addEventListener("submit", function (event) {
  event.preventDefault();
  console.log("Form handled with JavaScript");
});
```

## 26.5 Event bubbling

Many events bubble from the target element up through its ancestors. Event delegation uses this behavior to handle events on parent elements.

```js
document.querySelector("ul").addEventListener("click", function (event) {
  if (event.target.matches("li")) {
    console.log("Clicked:", event.target.textContent);
  }
});
```
