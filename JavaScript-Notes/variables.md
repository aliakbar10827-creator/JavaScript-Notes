# Variables in JavaScript

**A variable** is a named place used to store a value in a program.

## 1. Declaring a variable

JavaScript has three keywords for declaring variables: \`var\`, \`let\`, and \`const\`.

\`\`\`javascript
var name = "Ali";
let age = 16;
const city = "Quetta";

console.log(name);
console.log(age);
console.log(city);
\`\`\`

**Output:**
\`\`\`
Ali
16
Quetta
\`\`\`

## 2. Declaration and initialization

- **Declaration** means creating a variable.
- **Initialization** means giving a variable its first value.

\`\`\`javascript
let score; // declaration
score = 100; // initialization

console.log(score);
\`\`\`

**Output:**
\`\`\`
100
\`\`\`

## 3. Reassignment

Reassignment means giving an already-declared variable a new value.

\`\`\`javascript
let points = 10;
points = 20;

console.log(points);
\`\`\`

**Output:**
\`\`\`
20
\`\`\`

## 4. Variable naming rules

- Names can contain letters, digits, underscores (\`_\`), and dollar signs (\`$\`).
- Names cannot start with a digit.
- Names cannot contain spaces.
- JavaScript variable names are case-sensitive. \`age\` and \`Age\` are different.
- Reserved keywords, such as \`if\` and \`for\`, cannot be used as variable names.
- Use clear names that explain what the variable stores.

Example of valid variable names:

\`\`\`javascript
let firstName = "Ali";
let user_age = 16;
let $price = 500;

console.log(firstName);
console.log(user_age);
console.log($price);
\`\`\`

**Output:**
\`\`\`
Ali
16
500
\`\`\`

## 5. Important rules

- Use \`const\` by default when you do not need reassignment.
- Use \`let\` when the value needs to change.
- \`var\` is an older way to declare variables.
- A \`const\` variable must be initialized when it is declared.
- Variables declared with \`let\` or \`const\` cannot be redeclared in the same scope.
