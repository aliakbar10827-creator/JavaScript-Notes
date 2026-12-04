# 09. CSS Grid

CSS Grid is a two-dimensional layout system. It controls rows and columns together.

## Create a grid
    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 16px;
    }

The fr unit distributes available space among grid tracks.

## Responsive columns
    .grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1rem;
    }

## Automatic responsive layout
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
    }

## Rows and placement
    .layout {
      display: grid;
      grid-template-columns: 200px 1fr;
      grid-template-rows: auto 1fr auto;
    }

    .featured {
      grid-column: 1 / -1;
    }

## Named areas
    .page {
      display: grid;
      grid-template-areas:
        "header header"
        "sidebar content"
        "footer footer";
      grid-template-columns: 220px 1fr;
      gap: 1rem;
    }

Grid is useful for page layouts, galleries, dashboards, and card collections. Use Flexbox for primarily one-dimensional alignment and Grid when rows and columns need coordinated control.