# 03. CSS Colours, Values, and Units

## Colour formats
    h1 { color: red; }
    p { color: #333333; }
    .panel { background-color: rgb(240 240 240); }
    .overlay { background-color: rgba(0, 0, 0, 0.5); }

CSS supports named colours, hexadecimal, RGB, HSL, and modern colour functions.

## Common length units
- px: CSS pixel.
- %: relative to a containing value, depending on the property.
- em: relative to the element's font size for font-size, and generally to the element's computed font size for many other properties.
- rem: relative to the root element's font size.
- vw: one percent of viewport width.
- vh: one percent of viewport height.
- fr: a fraction of available space in CSS Grid tracks.

## Examples
    .container {
      width: 80%;
      max-width: 1100px;
      padding: 1rem;
      margin: 0 auto;
    }

## Useful functions
    .title { font-size: clamp(1.5rem, 4vw, 3rem); }
    .panel { width: min(100%, 700px); }

Use rem for scalable spacing and typography where appropriate. Choose units based on the layout behaviour you want, rather than using px for everything.