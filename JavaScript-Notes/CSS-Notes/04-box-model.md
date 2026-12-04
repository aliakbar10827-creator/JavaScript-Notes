# 04. The CSS Box Model

Every element is represented by a rectangular box.

## Four parts
1. Content: text, image, or other inner content.
2. Padding: space between content and border.
3. Border: line surrounding padding and content.
4. Margin: space outside the border.

## Example
    .card {
      width: 300px;
      padding: 20px;
      border: 2px solid #333;
      margin: 16px;
    }

With content-box, the declared width applies to the content only. Padding and border increase the total rendered width.

## box-sizing
    * {
      box-sizing: border-box;
    }

With border-box, the declared width includes content, padding, and border. This is a common global reset.

## Margin and padding shorthand
    .box { margin: 10px; }
    .box { padding: 10px 20px; }
    .box { margin: 5px 10px 15px 20px; }

Four-value order is top, right, bottom, left.

## Margin collapsing
Vertical margins of normal block elements can sometimes collapse into one margin. Padding does not collapse.

Use browser developer tools to inspect an element's box model and understand its actual dimensions.