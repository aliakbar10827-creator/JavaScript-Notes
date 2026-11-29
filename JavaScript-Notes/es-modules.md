# 31. ES Modules

ES modules let JavaScript code be split across files using `export` and `import`.

## 31.1 Named export

In `math.js`:

```js
export function add(a, b) {
  return a + b;
}

export const pi = 3.14159;
```

In `app.js`:

```js
import { add, pi } from "./math.js";

console.log(add(2, 3));
console.log(pi);
```

## 31.2 Default export

In `greet.js`:

```js
export default function greet(name) {
  console.log(`Hello ${name}`);
}
```

In another module:

```js
import greet from "./greet.js";

greet("Ali");
```

## 31.3 Important points

- A module has its own scope.
- Named exports are imported using their exported names (unless renamed).
- A module can have one default export.
- In browsers, use `<script type="module">`.
- Module imports and exports are resolved by the runtime or browser.
