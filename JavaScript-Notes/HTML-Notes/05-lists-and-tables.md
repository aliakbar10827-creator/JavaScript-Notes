# 05. HTML Lists and Tables

## Unordered list
Use <ul> when the order of items does not matter.

    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>

## Ordered list
Use <ol> when sequence or ranking matters.

    <ol>
      <li>Open the editor</li>
      <li>Create an HTML file</li>
      <li>Open it in a browser</li>
    </ol>

## Description list
    <dl>
      <dt>HTML</dt>
      <dd>Structures webpage content.</dd>
      <dt>CSS</dt>
      <dd>Styles webpage content.</dd>
    </dl>

## Tables
Use tables for tabular data, not for general page layout.

    <table>
      <caption>Course schedule</caption>
      <thead>
        <tr><th scope="col">Day</th><th scope="col">Topic</th></tr>
      </thead>
      <tbody>
        <tr><td>Monday</td><td>HTML</td></tr>
        <tr><td>Tuesday</td><td>CSS</td></tr>
      </tbody>
    </table>

- <tr> creates a row.
- <th> creates a header cell.
- <td> creates a data cell.
- <thead> and <tbody> group table content.
- <caption> gives the table a title.

Use scope on table headers to help assistive technology understand the table.