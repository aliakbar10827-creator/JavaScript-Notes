# 08. CSS Flexbox

Flexbox is a one-dimensional layout system. It arranges items in a row or column.

## Enable Flexbox
    .container {
      display: flex;
    }

## Main axis and cross axis
The main axis follows flex-direction. The cross axis is perpendicular to it.

## Container properties
    .container {
      display: flex;
      flex-direction: row;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 16px;
    }

- flex-direction: row, row-reverse, column, or column-reverse.
- justify-content: alignment along the main axis.
- align-items: alignment along the cross axis.
- flex-wrap: whether items can wrap.
- gap: spacing between items.

## Item properties
    .item {
      flex: 1 1 200px;
    }

- flex-grow: how an item can grow.
- flex-shrink: how an item can shrink.
- flex-basis: initial main size.
- align-self: alignment for one item.

## Common use cases
Flexbox is useful for navigation bars, button groups, card rows, and centering content.

Try changing flex-direction and justify-content in the browser to understand how the layout changes.