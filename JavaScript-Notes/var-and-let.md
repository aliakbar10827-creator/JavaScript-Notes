# var and let in JavaScript

\`var\` and \`let\` are keywords used to declare variables.

## 1. Using var

\`var\` allows you to declare a variable and change its value.

\`\`\`javascript
var name = "Ali";
name = "Ahmed";

console.log(name);
\`\`\`

**Output:**
\`\`\`
Ahmed
\`\`\`

You can also redeclare a \`var\` variable in the same scope.

\`\`\`javascript
var age = 15;
var age = 16;

console.log(age);
\`\`\`

**Output:**
\`\`\`
16
\`\`\`

## 2. Using let

\`let\` declares a variable whose value can be changed.

\`\`\`javascript
let city = "Quetta";
city = "Karachi";

console.log(city);
\`\`\`

**Output:**
\`\`\`
Karachi
\`\`\`

You cannot redeclare a \`let\` variable in the same scope.

\`\`\`javascript
let color = "Blue";
let color = "Red";
\`\`\`

**Output:**
\`\`\`
SyntaxError: Identifier 'color' has already been declared
\`\`\`

## 3. Difference between var and let

| Feature | var | let |
|---|---|---|
| Reassignment | Allowed | Allowed |
| Same-scope redeclaration | Allowed | Not allowed |
| Scope | Function scope | Block scope |
| Hoisting | Initialized as \`undefined\` | In TDZ until initialized |

## 4. Important rules

- Use \`let\` when you need to reassign a variable.
- \`let\` is block-scoped.
- \`var\` is function-scoped.
- Avoid using \`var\` in modern JavaScript when \`let\` or \`const\` is more suitable.
- Use \`const\` when you do not need to reassign the variable.
