# The Xigt Data Model

Xigt was made to facilitate computational processing of annotated
language data, so the data model was designed to be simple and
predictable.

A Xigt corpus has a root element [xigt-corpus](#xigt-corpus), which
contains a list of [igt](#igt) elements. Each [igt](#igt) element
contains a list of [tier](#tier) elements, each of which, in turn,
contains a list of [item](#item) elements.

<table>
<caption>The four-level data model: block diagram and XML serialization</caption>
<tr><td>
  <table>
    <tr><th>xigt-corpus</th></tr>
    <tr><td>
      <table>
        <tr><th>igt</th></tr>
        <tr><td>
          <table>
            <tr><th>tier</th></tr>
            <tr><td>
              <table><tr><th>item</th></tr></table>
              <table><tr><th>...</th></tr></table>
            </td></tr>
          </table>
          <table><tr><th>...</th></tr></table>
        </td></tr>
      </table>
      <table><tr><th>...</th></tr></table>
    </td></tr>
  </table>
</td>
<td>
  <pre class="code" lang="xml">
&lt;xigt-corpus&gt;
  &lt;igt&gt;
    &lt;tier&gt;
      &lt;item/&gt;
      ...
    &lt;/tier&gt;
    ...
  &lt;/igt&gt;
  ...
&lt;/xigt-corpus&gt;
</pre>
</td></tr>
</table>

Furthermore, the [xigt-corpus](#xigt-corpus), [igt](#igt), and
[tier](#tier) elements may optionally contain a list of
[metadata](#metadata) elements before their respective lists of data.

<table>
<caption>The data model with optional metadata: block
 diagram and XML serialization</caption>
<tr><td>
  <table>
    <tr><th>xigt-corpus</th></tr>
    <tr><td>
      <table><tr><th>metadata...</th></tr></table>
      <table>
        <tr><th>igt</th></tr>
        <tr><td>
          <table><tr><th>metadata...</th></tr></table>
          <table>
            <tr><th colspan="5">tier</th></tr>
            <tr><td>
              <table><tr><th>metadata...</th></tr></table>
              <table><tr><th>item...</th></tr></table>
            </td></tr>
          </table>
          <table><tr><th>...</th></tr></table>
        </td></tr>
      </table>
      <table><tr><th>...</th></tr></table>
    </td></tr>
  </table>
</td><td>
  <pre class="code" lang="xml">
&lt;xigt-corpus&gt;
  &lt;metadata/&gt;...
  &lt;igt&gt;
    &lt;metadata/&gt;...
    &lt;tier&gt;
      &lt;metadata/&gt;...
      &lt;item/&gt;...
    &lt;/tier&gt;
    ...
  &lt;/igt&gt;
  ...
&lt;/xigt-corpus&gt;
  </pre>
</td></tr>
</table>

Unlike some other data models of IGT, Xigt does not use element nesting
to show annotation alignments. Instead, reference attributes on the
annotation elements select the elements they annotate. While the
canonical serialization of Xigt data is in XML, the reference attributes
do not use XML's `ID` and `IDREF` to establish the link, but instead use
[alignment expressions](Alignment Expressions). By using alignment
expressions, these references can select more than one target element,
or can select parts of an element.

## Xigt Elements

### xigt-corpus

```xml
<xigt-corpus>...</xigt-corpus>
```

The [xigt-corpus](#xigt-corpus) element is a container of [igt](#igt)
elements.

**Contains:**

| element | occurrence |
| ------- | ---------- |
| [metadata](#metadata) | 0-or-more |
| [igt](#igt) | 0-or-more |

**Local Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `id` | optional | [Id](#id) |

**Inheritable Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `alignment-method` | optional | "gold" &#124; "vetted" &#124; "auto" |

### igt

```xml
<igt id="...">...</igt>
```

The [igt](#igt) element represents a single IGT instance and is a
container of [tier](#tier) elements. All tiers contained are data
relevant to the instance.

**Contains:**

| element | occurrence |
| ------- | ---------- |
| [metadata](#metadata) | 0-or-more |
| [tier](#tier) | 0-or-more |

**Local Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `id` | suggested | [Id](#id) |
| `type` | optional | Defined by the schema |

### tier

```xml
<tier id="..." type="...">...</tier>
```

The [tier](#tier) element contains all [item](#item) element pertaining
to one level of annotation. For instance, all morphemes for an IGT
instance will go in the same tier. Therefore, it is strongly suggested
that tiers have their `type` attribute specified. Occasionally there
will be multiple tiers with the same `type`, such as when an instance
contains multiple phrases, which could result in multiple words tiers
(one for segmenting each phrase).

In order to enable [alignment expressions](Alignment Expressions) to
work for the contained items, reference attributes of the same name must
be specified at the tier level and select the target tier of the
alignment expressions.

**Contains:**

| element | occurrence |
| ------- | ---------- |
| [metadata](#metadata) | 0-or-more |
| [item](#item) | 0-or-more |

**Local Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `id` | suggested; required for the tier to be the target of alignment | [Id](#id) |
| `type` | suggested | Defined by the schema |

**Reference Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `alignment` | optional | [Ref](#ref) |
| `content` | optional | [Ref](#ref) |
| `segmentation` | optional | [Ref](#ref) |

### item

```xml
<item id="...">...</item>
```

An [item](#item) element represents a datum within a [tier](#tier) of
related data. Items may have content that is specified locally, selected
via the `content` attribute, or both (local content takes priority).

**Contains:**

Text (optional)

**Local Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `id` | suggested; required for the item to be the target of alignment | [Id](#id)
| `type` | optional | Defined by the schema |

**Reference Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `alignment` | optional | [AlgnExpr](#algnexpr) |
| `content` | optional | [AlgnExpr](#algnexpr) |
| `segmentation` | optional | [AlgnExpr](#algnexpr) |

### metadata

(To be added.)

## Xigt Reference Attributes

Reference attributes in Xigt are used to specify alignments between
data. [Tier](#tier) elements use them to select one other tier (the
tier that it annotates), while [item](#item) elements generally use
[alignment expressions](Alignment Expressions) to do complex (or
not-so-complex) alignments. All Xigt documents allow three kinds of
reference attributes: [alignment](#alignment), [content](#content), and
[segmentation](#segmentation). Xigt extensions may define new reference
attributes, or may cause some tiers/items to disallow others.

### Reference Attribute Value Types

#### Id

An [Id](#id) reference attribute value is a string following this regular
expression:

```perl
/[A-Za-z][-.\w]*/
```

Some examples include `x`, `x1`, `Ex15`, and `x-1-b`.

#### Ref

[Ref](#ref) reference attribute values have the same form as [Ids](#id):

```perl
/[A-Za-z][-.\w]*/
```

#### AlgnExpr

The [AlgnExpr](#algnexpr) reference attribute value describes valid
[alignment expressions](Alignment Expressions):

```perl
/[A-Za-z][-.\w]*(\[\d+:\d+([,+]\d+:\d+)*\])?([,+][A-Za-z][-.\w]*  (\[\d+:\d+([,+]\d+:\d+)*\])?)*/
```

AlgnExpr values may be as simple as a [Ref](#ref) (e.g. `x3`), or it
could be much more nuanced (e.g. `x3[0:5+7:9],x5,x6[0:3]`).