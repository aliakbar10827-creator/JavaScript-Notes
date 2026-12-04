# 07. CSS Display and Positioning

## Display values
- block: starts on a new line and normally takes available inline space.
- inline: flows within text; width and height do not work like block sizing.
- inline-block: flows inline but accepts width and height.
- none: removes the element from layout and accessibility tree in typical use.
- flex: creates a flex formatting context.
- grid: creates a grid formatting context.

## Position values
    .relative { position: relative; }
    .absolute { position: absolute; top: 10px; right: 10px; }
    .fixed { position: fixed; bottom: 20px; right: 20px; }
    .sticky { position: sticky; top: 0; }

- static: normal default positioning.
- relative: stays in normal flow and can be offset.
- absolute: removed from normal flow and positioned against a containing block.
- fixed: positioned relative to the viewport in common cases.
- sticky: behaves like normal flow until a scroll threshold is reached.

## Overflow
    .scroll-area {
      max-height: 200px;
      overflow: auto;
    }

## z-index
z-index controls stacking order for positioned elements and certain other stacking contexts. A larger number does not always appear above everything because stacking contexts matter.

Use positioning for overlays and precise placement, but use Flexbox or Grid for most page layouts.