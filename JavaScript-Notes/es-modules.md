# 31. ES Modules

**Short definition:** ES Modules let you split JavaScript code into separate files and use code from one file in another.

**Important information:**
- `export` is used to share a function, variable, or class from a file.
- `import` is used to bring shared code into another file.
- Modules help keep code organized and easier to manage.
- In a browser, use `<script type="module">` to load a JavaScript module.

## 31.1 Named export

**Definition:** A named export lets you share one or more items by their names.

**In `math.js`:**

```js
export function add(a, b) {
  return a + b;
}

export const pi = 3.14159;
```

**In `app.js`:**

```js
import { add, pi } from "./math.js";

console.log(add(2, 3));
console.log(pi);
```

**Output:**

```text
5
3.14159
```

**Important information:** Use curly braces `{}` when importing named exports. The names must match the exported names unless you rename them.

## 31.2 Default export

**Definition:** A default export is the main item a file shares. A file can have only one default export.

**In `greet.js`:**

```js
export default function greet(name) {
  console.log(`Hello ${name}`);
}
```

**In another file:**

```js
import greet from "./greet.js";

greet("Ali");
```

**Output:**

```text
Hello Ali
```

**Important information:** You do not need curly braces when importing a default export. You can choose the name used for the import.

## 31.3 Important points

- **Own scope:** Variables inside a module are not automatically available in other files.
- **Named exports:** Import them using their names inside curly braces.
- **Default export:** A module can have one default export.
- **Browser use:** Add `type="module"` to the script tag.
- **File paths:** Import paths usually include the file name and extension, such as `"./math.js"`.

## 31.4 Renaming imports

**Definition:** Use `as` to give an imported named item a different name in your file.

**Example:**

```js
import { add as sumNumbers } from "./math.js";

console.log(sumNumbers(4, 5));
```

**Output:**

```text
9
```

**Explanation:** The function is named `add` in `math.js`, but we use the name `sumNumbers` in this file.

## 31.5 Importing everything as a namespace

**Definition:** Use `import * as` to bring all named exports from a file together under one name.

**Example:**

```js
import * as math from "./math.js";

console.log(math.add(2, 3));
console.log(math.pi);
```

**Output:**

```text
5
3.14159
```

**Explanation:** The name `math` is used to access the exported items, such as `math.add` and `math.pi`.

## 31.6 Using modules in an HTML page

**Definition:** Use `type="module"` in the HTML script tag to load a JavaScript file as a module.

**Example:**

```html
<script type="module" src="./app.js"></script>
```

**Important information:**
- The browser loads `app.js` as a module.
- You can use `import` and `export` in module files.
- For browser projects, run the page through a local development server instead of opening it directly with a `file://` URL.
- This example only loads the file, so it does not produce a console output by itself.
