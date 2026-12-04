# 02. HTML Elements, Tags, and Attributes

## Tags and elements
A tag is markup such as <p> or </p>. An element usually includes an opening tag, content, and a closing tag.

    <p>This is a paragraph.</p>

Some elements are void elements and do not wrap content. Examples include <img>, <br>, <hr>, <input>, and <meta>.

## Attributes
Attributes provide extra information about an element. They are written in the opening tag.

    <a href="https://example.com" target="_blank">Visit example</a>
    <img src="photo.jpg" alt="A mountain view">

Common attributes:
- id: unique identifier within a page.
- class: reusable name for grouping elements.
- href: destination of a link.
- src: location of an image or other resource.
- alt: text alternative for an image.
- title: additional advisory information.

## Nesting
Elements can be placed inside other elements.

    <section>
      <h2>About me</h2>
      <p>I am learning HTML.</p>
    </section>

Close nested elements in the reverse order in which they were opened.

## Boolean attributes
Some attributes are true when present, such as disabled, checked, and required.

    <input type="text" required>
    <button disabled>Unavailable</button>