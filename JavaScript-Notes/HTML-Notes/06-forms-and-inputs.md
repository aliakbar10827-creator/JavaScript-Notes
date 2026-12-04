# 06. HTML Forms and Input Elements

## What is a form?
A <form> groups controls that collect information from a user.

    <form action="/signup" method="post">
      <label for="username">Name</label>
      <input id="username" name="username" type="text" required>

      <label for="email">Email</label>
      <input id="email" name="email" type="email" required>

      <button type="submit">Sign up</button>
    </form>

## Common input types
- text: ordinary text.
- email: email address.
- password: concealed text entry.
- number: numeric input.
- date: date selection.
- checkbox: independent on/off choice.
- radio: one choice from a group.
- file: file selection.
- submit: submits a form.

## Other form controls
    <textarea name="message" rows="4" cols="30"></textarea>

    <select name="country">
      <option value="pk">Pakistan</option>
      <option value="other">Other</option>
    </select>

## Important attributes
- name: key used when form data is submitted.
- value: control's value.
- placeholder: short input hint; it does not replace a label.
- required: makes a value mandatory.
- minlength and maxlength: text-length constraints.
- min and max: numeric or date limits.

Always connect a <label> to its control using matching for and id values. Client-side validation improves usability but server-side validation is also necessary.