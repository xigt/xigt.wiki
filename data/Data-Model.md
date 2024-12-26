
 > [[Home]] ▸ [[Introduction]] ▸ **Data Model**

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
[alignment expressions](Alignment-Expressions). By using alignment
expressions, these references can select more than one target element,
or can select parts of an element.

# Xigt Elements

## xigt-corpus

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

## igt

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

## tier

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

In order to enable [alignment expressions](Alignment-Expressions) to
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
| `alignment` | optional | [IdRef](#idref) |
| `content` | optional | [IdRef](#idref) |
| `segmentation` | optional | [IdRef](#idref) |

## item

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

## metadata

```xml
<metadata id="...">...</metadata>
<metadata ref="..." />
```

A [metadata](#metadata) element contains information about the data that
shares the element's scope. For instance, metadata specified
on an [igt](#igt) element is applicable to the igt element and its
descendants, but not to other igt elements. While metadata has scope over
elements and their descendants, it is not inherited by them. For example,
if a [xigt-corpus](#xigt-corpus) has metadata to encode the source document
that the IGT instances come from, an igt element in that corpus does
not have that source on its own metadata set, but instead it belongs to a
corpus that has the metadata. This property allows the same kind of
metadata to be specified more than once (e.g. a corpus comprised of multiple
sources), as later specifications don't override or clear previous
specifications. If one has multiple metadata of the same type at the corpus
level but wants to be more specific at a lower level, the lower level can
use a `ref` attribute to select a metadata set defined at the corpus level.

The content of Metadata, unlike other kinds of Xigt data, is unconstrained,
as long as some schema allows it. As with [tiers](#tier), a `type` attribute
selects what form the content may take. Xigt's [basic
schema](Basic Schema#metadata) defines the `xigt-meta` type, which allows a
small set of `meta` elements for encoding language, source, date, author, or
comments. For example:

```xml
<xigt-corpus>
  <metadata type="xigt-meta" id="md1">
    <meta type="source">Borthen, Kaja. Norwegian Bare Singulars. 2003.</meta>
  </metadata>
  ...
</xigt-corpus>
```

Other kinds of metadata may be embedded, with an appropriate schema extension,
such as [OLAC metadata](http://www.language-archives.org/OLAC/metadata.html),
as shown below:

```xml
<xigt-corpus>
  <metadata type="olac" id="md1">
    <olac:olac xmlns:olac="http://www.language-archives.org/OLAC/1.1/"
     xmlns="http://purl.org/dc/elements/1.1/"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:schemaLocation="http://www.language-archives.org/OLAC/1.1/
        http://www.language-archives.org/OLAC/1.1/olac.xsd">
      <creator>Hrafnbjargarson, Gunnar Hrafn</creator>
      <date>2004</date>
      <title>Person meets case: Restrictions on nominative objects in Icelandic</title>
    </olac:olac>
  </metadata>
  ...
</xigt-corpus>
```

If an element references previously defined metadata, no attributes besides `ref`
are allowed, and neither are element contents.

**Contains:**
(Determined by the `type` attribute, or nothing if the `ref` attribute is used)

**Local Attributes:**

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `id` | suggested; required for the metadata to be referenced by descendant elements | [Id](#id) |
| `type` | required | Defined by the schema |

or

| attribute | occurrence | value |
| --------- | ---------- | ----- |
| `ref` | required | [IdRef](#idref) |

# Xigt Reference Attributes

Reference attributes in Xigt are used to specify alignments between
data. [Tier](#tier) elements use them to select one other tier (the
tier that it annotates), while [item](#item) elements generally use
[alignment expressions](Alignment-Expressions) to do complex (or
not-so-complex) alignments with other items. All Xigt documents allow
three kinds of reference attributes: [alignment](#alignment),
[content](#content), and [segmentation](#segmentation). Xigt extensions
may define new reference attributes, or may cause some tiers/items to
disallow others.

Let me repeat that: [tier](#tier) elements use reference attributes to
refer to other tiers, while [item](#item) elements use them to refer to
other items. Xigt thus has a constraint to enforce this:

> If an item in tier `a` refers to an item in tier `b` using the
> reference attribute R, then tier `a` must refer to tier `b` using
> reference attribute R.

Put another way, when a tier uses a reference attribute to refer to
another tier, items in he referred tier become available for reference
by items in the referring tier when using the same reference attribute.
It may help to look at an XML example.

This is valid:

```xml
<tier id="a">
  <item id="a1"/>
</tier>
<tier id="b" alignment="a">
  <item id="b1" alignment="a1"/>
</tier>
```

Tier `b` aligns to tier `a`, so the item `b1` is allowed to align to
item `a1`. The following is not valid:

```xml
<tier id="a">
  <item id="a1"/>
</tier>
<tier id="b">
  <item id="b1" alignment="a1"/>
</tier>
```

Here, the item `b1` aligns to item `a1`, but tier `b` did not align to
tier `a`, so it is an invalid reference. Note that the following is also
invalid:

```xml
<tier id="a">
  <item id="a1"/>
</tier>
<tier id="b" content="a">
  <item id="b1" alignment="a1"/>
</tier>
```

In this case, tier `b` *does* refer to tier `a`, but it does so using
the `content` attribute. Because item `b1` doesn't refer to item `a1`
with the same reference attribute, this is an invalid reference.

## Id Attributes

In order for the reference attributes to work, elements that are the
target of a reference must establish an identifier with the [`id`
attribute](#idattribute). The `id` attribute may appear on any Xigt
element, but is generally only the target of reference on [tier](#tier)
and [item](#item) elements. Identifiers must follow the [Id](#id)
format.

## Reference Attribute Types

Only the following three attributes are given an interpretation in the
core Xigt format, but extensions can allow additional types.

### alignment

```xml
<tier type="morphemes" id="m">
  <item id="m1">perro</item>
</tier>
<tier type="glosses" id="g" alignment="m">
  <item id="g1" alignment="m1">dog</item>
</tier>
```

The [alignment](#alignment) attribute aligns data or annotations with
other data, such as for aligning an English gloss gram "dog" with a
Spanish morpheme token "perro". In Xigt, [tiers](#tier) and
[items](#item) with [`id` attributes](#idattribute) may be aligned
explicitly. The [alignment](#alignment) attribute is the most important
reference attribute in Xigt, as it is the primary way to relate the data
"interlinearly".

The [alignment](#alignment) reference attribute can co-occur with the
[content](#content) reference attribute, but not the
[segmentation](#segmentation) reference attribute.

### content

```xml
<tier type="words" id="w">
  <item id="w1">baixou</item>
</tier>
<tier type="morphemes" id="m" alignment="w" content="w">
  <item id="m1" alignment="w1[0:3]" content="w1[0:3]"/>
  <item id="m2" alignment="w1[4:6]" content="w1[4:6]"/>
</tier>
```

The [content](#content) attribute uses
[alignment expressions](Alignment-Expressions) to select the content of
[item](#item) elements from other items. In the example above, the
morphemes tier has two morphemes for the single word "baixou". Rather
than write out the content of the morphemes "bai" and "xou", the content
is taken directly from the words item. The [alignment](#alignment)
attribute shows that the morphemes are a kind of annotation of the word.
While this example is a bit contrived (the [segmentation](#segmentation)
attribute is much more appropriate for these cases), it is useful to
show the difference between [content](#content) and
[alignment](#alignment): where an item represents an annotation,
[alignment](#alignment) selects the target of the annotation, while
content selects the form (or label) of the annotation.

The [content](#content) attribute is perhaps most relevant when doing
[standoff annotation](Standoff Annotation In Xigt), where the target and
content of annotation come from difference sources.

The [content](#content) reference attribute can co-occur with the
[alignment](#alignment) reference attribute, but not the
[segmentation](#segmentation) reference attribute.

### segmentation

```xml
<tier type="words" id="w">
  <item id="w1">baixou</item>
</tier>
<tier type="morphemes" id="m" segmentation="w">
  <item id="m1" segmentation="w1[0:3]"/>
  <item id="m2" segmentation="w1[4:6]"/>
</tier>
```

It is fairly common for a tier to simply provide a segmentation or
tokenization of a previous tier, such as words from phrases or morphemes
from words, so as a convenience the [segmentation](#segmentation)
attribute both selects content and aligns to its source.

The [segmentation](#segmentation) reference attribute cannot co-occur
with the [alignment](#alignment) or [content](#content) reference
attributes.

## Reference Attribute Value Types

### Id

An [Id](#id) attribute value is a string following this regular
expression:

```perl
/[A-Za-z][-.\w]*/
```

Some examples include `x`, `x1`, `Ex15`, and `x-1-b`.

This is similar to XML's [ID](http://www.w3.org/TR/2000/REC-xml-20001006#id)
type, but follows Xigt's format for identifiers.

### IdRef

[IdRef](#idref) reference attribute values have the same form as [Ids](#id):

```perl
/[A-Za-z][-.\w]*/
```

This is similar to XML's
[IDREF](http://www.w3.org/TR/2000/REC-xml-20001006#idref) type, but follows
Xigt's format for identifiers.

### IdRefs

[IdRefs](#idrefs) reference attribute values are a space-separated list of
[Ids](#id):

```perl
/([a-zA-Z][-.\w]*)(\s+[a-zA-Z][-.\w]*)*/
```
This is similar to XML's
[IDREFS](http://www.w3.org/TR/2000/REC-xml-20001006#idrefs) type, but follows
Xigt's format for identifiers.

### AlgnExpr

The [AlgnExpr](#algnexpr) reference attribute value describes valid
[alignment expressions](Alignment-Expressions):

```perl
/[A-Za-z][-.\w]*(\[\d+:\d+([,+]\d+:\d+)*\])?([,+][A-Za-z][-.\w]*(\[\d+:\d+([,+]\d+:\d+)*\])?)*/
```

The regular expression is rather difficult for a human to parse, so to
put it (somewhat) more simply, an AlgnExpr reference attribute value
contains selections which consist of an [Id](#id) and an optional span
list within square brackets. Each span is a numeric range, encoded
using two 0-based indices joined with a colon. Both selections and spans
can be joined with operators `+` or `,`.

AlgnExpr values may be as simple as a [IdRef](#idref) (e.g. `x3`), or it
could be much more nuanced (e.g. `x3[0:5+7:9],x5+x6[0:3]`).