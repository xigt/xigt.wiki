# The Xigt Data Model

Xigt was made to facilitate computational processing of annotated
language data, so the data model was designed to be simple and
predictable.

A Xigt corpus has a root element **xigt-corpus**, which contains a list
of **igt** elements. Each **igt** element contains a list of **tier**
elements, which in turn contain a list of **item** elements.

<table style="border: solid">
  <tr><th>xigt-corpus</th></tr>
  <tr><td>
    <table style="border: solid">
      <tr><th>igt</th></tr>
      <tr><td>
        <table style="border: solid">
          <tr><th colspan="3">tier</th></tr>
          <tr><td>
            <table style="border: solid"><tr><th>item</th></tr></table>
          </td><td>
            <table style="border: solid"><tr><th>item</th></tr></table>
          </td><td>
            <table style="border: solid"><tr><th>...</th></tr></table>
          </td></tr>
        </table>
      </td></tr>
    </table>
  </td></tr>
</table>