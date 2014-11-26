# The Xigt Data Model

Xigt was made to facilitate computational processing of annotated
language data, so the data model was designed to be simple and
predictable.

A Xigt corpus has a root element **xigt-corpus**, which contains a list
of **igt** elements. Each **igt** element contains a list of **tier**
elements, each of which, in turn, contain a list of **item** elements.
Furthermore, the **xigt-corpus**, **igt**, and **tier** elements may
optionally contain a list of **metadata** elements before their
respective lists of data.

<table style="border: solid">
  <tr><th>xigt-corpus</th></tr>
  <tr><td>
    <table style="border: dashed"><tr><th>metadata ...</th></tr></table>
  </td></tr>
  <tr><td>
    <table style="border: solid">
      <tr><th>igt</th></tr>
      <tr><td>
        <table style="border: dashed"><tr><th>metadata ...</th></tr></table>
      </td></tr>
      <tr><td>
        <table style="border: solid">
          <tr><th colspan="2">tier</th></tr>
          <tr><td colspan="2">
            <table style="border: dashed"><tr><th>metadata ...</th></tr></table>
          </td></tr>
          <tr>
            <td><table style="border: solid"><tr><th>item</th></tr></table></td>
            <td><strong>...</strong></td>
          </tr>
        </table>
      </td></tr>
      <tr><td><center><strong>...</strong></center></td></tr>
    </table>
  </td></tr>
  <tr><td><center><strong>...</strong></center></td></tr>
</table>

Unlike other data models of IGT, Xigt does not use element nesting to
show annotation alignments. Instead, reference attributes on the
annotation elements select the elements they annotate. While the
canonical serialization of Xigt data is in XML, the reference attributes
do not use XML's `ID` and `IDREF` to establish the link, but instead use
[alignment expressions](Alignment Expressions). By using alignment
expressions, these references can select more than one target element,
or can select parts of an element.
