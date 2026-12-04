# 10. CSS Responsive Design

Responsive design makes a webpage work well across different screen sizes and devices.

## Viewport meta tag
Add this inside the HTML <head>:

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

## Media queries
    .container {
      width: min(100% - 2rem, 1100px);
      margin-inline: auto;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1rem;
    }

    @media (max-width: 700px) {
      .cards {
        grid-template-columns: 1fr;
      }
    }

A media query applies styles when its condition matches.

## Flexible images
    img {
      max-width: 100%;
      height: auto;
    }

## Responsive techniques
- Prefer flexible layouts over fixed page widths.
- Use Flexbox and Grid.
- Use relative units where suitable.
- Use max-width to keep long content readable.
- Test with browser developer tools at different viewport sizes.
- Ensure buttons and links are usable on touch screens.

## Mobile-first approach
Start with styles for smaller screens, then add media queries for larger screens when the layout needs more space.

Responsive design is not just shrinking content. Make sure text, navigation, images, and controls remain understandable and usable.