# 03. Headings, Paragraphs, and Text Formatting

## Headings
HTML provides six heading levels, from <h1> to <h6>.

    <h1>Main page heading</h1>
    <h2>Section heading</h2>
    <h3>Subsection heading</h3>

Use headings to create a logical outline, not simply to make text look large.

## Paragraphs and line breaks
    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>
    <p>First line<br>Second line</p>

Use <br> for a meaningful line break, not to create page spacing. Use CSS for visual spacing.

## Text meaning
    <strong>Important information</strong>
    <em>Emphasized text</em>
    <mark>Highlighted text</mark>
    <small>Fine print</small>
    <del>Removed text</del>
    <ins>Inserted text</ins>
    <code>const total = 10;</code>

<strong> and <em> communicate importance or emphasis. Prefer meaningful elements over purely visual formatting.

## Quotations
    <blockquote cite="https://example.com">
      A longer quotation.
    </blockquote>
    <q>A short quotation</q>

Use <pre> for preformatted text when whitespace should be preserved.