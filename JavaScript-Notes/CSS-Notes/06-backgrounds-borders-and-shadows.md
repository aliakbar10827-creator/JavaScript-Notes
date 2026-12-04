# 06. CSS Backgrounds, Borders, and Shadows

## Background colours and images
    .hero {
      background-color: #eef2ff;
      background-image: url("hero.jpg");
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
    }

## Borders
    .card {
      border: 1px solid #ddd;
      border-radius: 12px;
    }

The border shorthand can set width, style, and colour. Common styles include solid, dashed, dotted, and none.

## Shadows
    .card {
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
    }

## Gradients
    .banner {
      background: linear-gradient(90deg, #2563eb, #7c3aed);
    }

## Outline
    button:focus-visible {
      outline: 3px solid orange;
      outline-offset: 3px;
    }

An outline does not take up layout space like a border. Keep keyboard focus indicators visible and avoid using shadows or colour as the only way to communicate important information.