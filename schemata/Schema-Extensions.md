
 > [[Home]] ▸ [[Schemata]] ▸ **Schema Extensions**

## Example extensions

### Parts of speech

Part of speech (POS) tags are a common and simple annotation of words (and
sometimes morphemes). This extension provides the "pos" tier, which has no
special properties. A "pos" tier that annotates a "words" tier would look like
this in the XML:

```xml
<tier type="words" id="w">
  <item id="w1">Nay-ka</item>
  <item id="w2">ai-eykey</item>
  <item id="w3">pap-ul</item>
  <item id="w4">mek-i-ess-ta</item>
</tier>
<tier type="pos" id="w-pos" alignment="w">
  <item id="w-pos1" alignment="w1">PRP</item>
  <item id="w-pos2" alignment="w2">NN</item>
  <item id="w-pos3" alignment="w3">NN</item>
  <item id="w-pos4" alignment="w4">V</item>
</tier>
```

This XML could be validated with the following extension:

```awk
include "xigt.rnc" {
  Tier |= grammar { include "xigt-tier.rnc" {
    Tier.type = "pos"
  }}
}
```

##### Restricting the tagset

Some may wish to restrict the tagset so improper tags are caught during
validation. This is easily possible with the following extension:

```awk
include "xigt.rnc" {
  Tier |= grammar { include "xigt-tier.rnc" {
    Tier.type = "pos"
    Item.content = ("NN" | "NNP" | "NNS" | "V" | "VBD" | ... )
    Item.cntref = notAllowed
  }}
}
```

Here, `Item.cntref = notAllowed` prevents the "content" reference attribute
from selecting content (that might not conform to the tagset, and cannot be
validated by the schema). 

### Phrase structure

There are many ways one could encode syntactic structures in Xigt, but the
following is a reasonably robust way, even if it is a little verbose. One
interesting thing about this is that non-terminal nodes refer to other items
in the phrase-structure information, so they refer to their own tier. The XML
would look like this:

```xml
<tier type="phrase-structure" id="ps" alignment="w" children="ps">
  <item id="ps1" alignment="w1">PRP</item>
  <item id="ps2" alignment="w2">NN</item>
  <item id="ps3" alignment="w3">NN</item>
  <item id="ps4" alignment="w4">V</item>
  <item id="ps5" children="ps3 ps4">VP</item>
  <item id="ps6" children="ps2 ps5">VP</item>
  <item id="ps7" children="ps1 ps6">S</item>
</tier>
```

If the value of the terminal nodes look a lot like 
[part of speech](#partsofspeech) tags that are defined in another tier, it
might be useful to use a
[content](Data-Structures#ReferenceAttributeBearer_content) reference
attribute to select it instead of spelling it out redundantly. Similarly, if
the part of speech tags come _from_ the phrase structure tree, then the
content reference could be placed on the "pos" tier (i.e. going the other
way).

For this kind of phrase structure encoding, the only special property of the
tier is the "children" reference attribute. Here is what the schema would
look like:

```awk
include "xigt.rnc" {
    Tier |= grammar { include "xigt-tier.rnc" {
      Tier.type = "phrase-structure"
      Tier.segref = notAllowed
      Item.segref = notAllowed
      Tier.attrs = attribute children { AlgnExpr }
      Item |= grammar { include "xigt-item.rnc" }
      Item |= grammar { include "xigt-item.rnc" {
          Item.alnref = notAllowed
          Item.attrs = attribute children { AlgnExpr }
      }}
    }}
} 
```

The lines with `*.segref = notAllowed` are not necessary, but are used here to
block [segmentation](Data-Structures#ReferenceAttributeBearer_segmentation)
refrence attributes from being used in the tier, as they aren't very useful
for phrase-structure information. The two `Item |= ...` lines give two
different possibilities for `<item>` elements: one has no special constraints,
so it can use the "alignment" reference attribute; the other disallows the
"alignment" reference attribute and provides the "children" reference
attribute. This way prevents any one `<item>` element from having both
attributes specified, which would be invalid phrase structure.

##### Null elements

Some syntactic annotation tools insert "null elements" (or "empty categories")
into a parse tree when there is ellipsis or hypothesized movement of elements.
These can be modeled with some extra attributes.

### Dependencies

### Bilingual Alignments