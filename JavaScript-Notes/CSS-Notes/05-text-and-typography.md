# 05. CSS Text and Typography

## Font properties
    body {
      font-family: Arial, sans-serif;
      font-size: 16px;
      font-weight: 400;
      line-height: 1.6;
    }

- font-family chooses typefaces and fallback fonts.
- font-size controls text size.
- font-weight controls thickness.
- line-height controls line spacing.
- font-style can make text italic.

## Text alignment and decoration
    h1 { text-align: center; }
    a { text-decoration: none; }
    .muted { color: #666; }
    p { letter-spacing: 0.2px; }

## Text transformation and wrapping
    .label { text-transform: uppercase; }
    .long-text { overflow-wrap: anywhere; }

## Web fonts
Use @font-face to load a font file you are licensed to use, or use a trusted font provider. Always provide fallback fonts.

    @font-face {
      font-family: "MyFont";
      src: url("my-font.woff2") format("woff2");
      font-display: swap;
    }

Choose readable font sizes, line lengths, and contrast. Typography should make content easy to read on different screen sizes.