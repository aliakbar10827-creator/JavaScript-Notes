# 08. HTML Accessibility Basics

Accessibility helps people with different abilities use websites.

## Useful practices
1. Add a meaningful page title.
2. Use headings in a logical order.
3. Add descriptive alt text to informative images.
4. Give every form control a visible, associated label.
5. Use buttons for actions and links for navigation.
6. Make sure content can be used with a keyboard.
7. Use sufficient colour contrast.
8. Do not communicate meaning using colour alone.

## Keyboard-friendly controls
Native HTML buttons, links, and form controls already support keyboard interaction.

    <button type="button">Open menu</button>
    <a href="help.html">Help page</a>

Do not use a clickable <div> when a real button or link is appropriate.

## Page language
    <html lang="en">

Set the language to match the page's main content.

## Test your page
- Navigate using Tab and Shift + Tab.
- Check that focus is visible.
- Check image alternatives.
- Check form labels and error messages.
- Zoom the page to make sure content remains usable.

Accessibility should be considered while building a page, not added only at the end.