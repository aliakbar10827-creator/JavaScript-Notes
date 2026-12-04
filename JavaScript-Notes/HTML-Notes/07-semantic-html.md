# 07. Semantic HTML

## What is semantic HTML?
Semantic elements describe the purpose of the content they contain. They make page structure easier for browsers, developers, and assistive technologies to understand.

## Common semantic elements
    <header>Site or section introduction</header>
    <nav>Primary navigation links</nav>
    <main>
      <article>
        <h1>Article title</h1>
        <p>Article content.</p>
      </article>
      <section>
        <h2>Related information</h2>
      </section>
      <aside>Related sidebar content</aside>
    </main>
    <footer>Footer information</footer>

- <header>: introductory content.
- <nav>: a group of navigation links.
- <main>: the page's main content; normally one visible main element.
- <article>: self-contained content that can stand on its own.
- <section>: a thematic grouping, usually with a heading.
- <aside>: related or supplementary content.
- <footer>: footer for a page or section.

## Semantic vs generic elements
Use <div> when a generic block container is needed and <span> for a generic inline container. Prefer a semantic element when it accurately describes the content.

## Benefits
- Clearer, more maintainable code.
- Better document structure.
- Improved support for assistive technologies.
- More meaningful page content for tools and search systems.