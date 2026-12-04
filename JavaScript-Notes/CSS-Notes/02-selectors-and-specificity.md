# 02. CSS Selectors and Specificity

## Basic selectors
    /* Element selector */
    p { color: #333; }

    /* Class selector */
    .card { padding: 16px; }

    /* ID selector */
    #main-title { font-size: 2rem; }

    /* Universal selector */
    * { box-sizing: border-box; }

## Grouping selectors
    h1, h2, h3 {
      font-family: Arial, sans-serif;
    }

## Combinators
    article p { color: gray; }     /* descendant */
    article > p { margin: 0; }     /* direct child */
    h2 + p { font-weight: bold; }  /* adjacent sibling */
    h2 ~ p { line-height: 1.5; }   /* later siblings */

## Attribute and pseudo-class selectors
    input[type="email"] { width: 100%; }
    a:hover { text-decoration: underline; }
    button:focus-visible { outline: 2px solid blue; }
    li:first-child { font-weight: bold; }

## Pseudo-elements
    p::first-letter { font-size: 2em; }
    .required::after { content: " *"; }

## Specificity
Specificity helps determine which selector wins when declarations conflict. In simplified order:
- Inline styles have high priority within the author style context.
- ID selectors are stronger than class, attribute, and pseudo-class selectors.
- Class, attribute, and pseudo-class selectors are stronger than element and pseudo-element selectors.
- If specificity is equal, later applicable rules usually win.

Prefer simple class-based selectors. Avoid unnecessary IDs and repeated !important declarations.