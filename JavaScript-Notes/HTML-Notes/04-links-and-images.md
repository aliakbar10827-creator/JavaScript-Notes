# 04. HTML Links and Images

## Links
The <a> element creates a hyperlink. Its href attribute specifies the destination.

    <a href="https://developer.mozilla.org/">Learn HTML</a>
    <a href="about.html">About page</a>
    <a href="#contact">Go to contact section</a>

For a link that opens a new tab, use rel="noopener noreferrer" with target="_blank".

    <a href="https://example.com" target="_blank" rel="noopener noreferrer">
      Open example
    </a>

## Images
The <img> element displays an image.

    <img src="images/cat.jpg" alt="A cat sitting by a window">

- src identifies the image file.
- alt provides a text alternative.
- width and height can reserve the image's layout space.

## Figure and caption
    <figure>
      <img src="mountain.jpg" alt="Snow-covered mountain">
      <figcaption>A mountain in winter.</figcaption>
    </figure>

## File paths
- Same folder: photo.jpg
- Inside a folder: images/photo.jpg
- Parent folder: ../photo.jpg
- Full web address: https://example.com/photo.jpg

Use descriptive alt text when an image communicates information. Use alt="" for decorative images that should be ignored by assistive technology.