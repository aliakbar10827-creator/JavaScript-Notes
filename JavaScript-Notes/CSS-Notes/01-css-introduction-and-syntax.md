# 01. CSS Introduction and Syntax

## What is CSS?
CSS stands for Cascading Style Sheets. It controls the presentation and layout of HTML documents, including colours, spacing, fonts, and responsive layouts.

## CSS rule
    p {
      color: blue;
      font-size: 18px;
    }

- p is the selector.
- color is a property.
- blue is a value.
- A declaration is a property and its value.
- A declaration block contains declarations inside braces.

## Ways to add CSS

### External stylesheet
    <link rel="stylesheet" href="styles.css">

This is usually the best choice for styles shared across pages.

### Internal stylesheet
    <style>
      h1 { color: navy; }
    </style>

Place it inside the document's <head>.

### Inline style
    <p style="color: green;">Hello</p>

Inline styles are useful in limited cases but are harder to maintain.

## CSS comments
    /* This is a CSS comment */

## The cascade
When multiple declarations apply to an element, the browser considers origin, importance, cascade layers, specificity, and source order. Avoid relying on many conflicting rules; keep styles organized.