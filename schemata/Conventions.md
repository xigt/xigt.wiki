
 > [[Home]] ▸ [[Schemata]] ▸ **Conventions**

The conventions listed here are not strictly part of any schema, but rather
are a collection of good practices to keep your data intuitive and
maintainable.

## Id Naming

[Ids](Data-Model#id) may be placed on any structural element in the
[[Data Model]], and it is encouraged that all elements have an id. There are
two namespace levels for ids. The first includes the
[XigtCorpus](Data-Model#xigt-corpus), [Metadata](Data-Model#metadata) directly
under XigtCorpus, and [Igt](Data-Model#igt) elements. The second includes
everything _under_ an Igt element, including Metadata,
[Tier](Data-Model#tier), and [Item](Data-Model#item) elements. This means that
Tier and Item ids only need to be unique within an Igt, not within a document.
Considering this, the following conventions are useful for object ids:

* **1-based numbering**: for ids enumerating objects with numbers, start from
  1, not 0
* **Enumerate with integers** for XigtCorpus, IGT, and Item objects, but
  **not Tiers**
* "**xc<i>X</i>**" for XigtCorpus (e.g. "xc1")
* "**i<i>X</i>**" or "**igt<i>X</i>**" (e.g. "i2" / "igt2") for IGT. It is
  fine to have some delimited subscript for alternative constructions or
  something similar, such as "i2_a" and "i2_b"
* **<i>T</i>** for tiers, where _T_ is a short abbreviation (ideally just
  one letter) of the tier type, such as "p" for "phrases"
* **<i>T</i><i>X</i>** for Items, where _T_ is its tier's ID and _X_ is the
  enumerating index (e.g. "p1" for the first item on the "p" tier). If one
  wants to give an idea of the grouping of items in the alignment
  structure, dot-notation can be used in _X_. For instance, the the second
  gloss of the third morpheme of the first word may have an id like
  "g1.3.2" instead of "g6" or something similarly opaque.

Since Tier IDs are not supposed to enumerate with numeric indices, there may
be name collisions for similar tiers. The following can help mitigate some
of the collisions:

* **Use mnemonic abbreviations** for tiers with the same initial letter. For
  instance, a "part of speech" tier may not be able to use "p" as its ID
  because "phrases" already uses "p". In this case, "pos" would be a better
  choice.
* **A-T** distinguishes tiers that have the same type but annotate different
  tiers; _A_ is the ID of the aligned tier. For instance, a "words" tier
  annotating a "translations" tier may be "t-w" (or just "tw" if it is
  unambiguous).
* **AX-T** distinguishes tiers that have the same type but annotate
  different _items_ (where all items on the tier annotate a single item from
  the alinged tier); _AX_ is the ID of the aligned item. For instance, if
  there are two translations with IDs "t1" and "t2", then a "words" tier can
  be created with ID "t1-w" to segment the first one, and another with ID
  "t2-w" to segment the other.
* **T_Z** distinguishes multiple tiers that have the same type and annotate
  the same thing (i.e. alternative analyses); _Z_ is an alphabetic index.
  For example, if multiple "pos" (part of speech) tiers (likely with data
  from different POS taggers) annotate the same "words" tier, they can be
  enumerated "pos_a", "pos_b", etc. If necessary, more letters can be
  appended ("pos_aa", "pos_ab", etc.)

It is important to note that id names have no bearing on the interpretation of
an IGT, but they do help humans understand the data better.

## Tier and Item ordering

Object lists in Xigt are ordered (as are element lists in XML), and
occasionally these orderings are important. Alignments via reference
attributes don't need to be specified in the order of the objects they
refer to, but it is preferred. That is, **aligning tiers should follow the
tiers they align to**. It makes the data much easier to follow and, for
some processing tasks, makes the interpretation of the data easier.

For example, this is bad:

```xml
<tier id="w" type="words" segmentation="p">
  <item id="w1" segmentation="p1[0:6]" />
  <item id="w2" segmentation="p1[7:13]" />
</tier>
<tier id="p" type="phrases">
  <item id="p1">inu=ga hoe-ru</item>
</tier>
```

This is better:
```xml
<tier id="p" type="phrases">
  <item id="p1">inu=ga hoe-ru</item>
</tier>
<tier id="w" type="words" segmentation="p">
  <item id="w1" segmentation="p1[0:6]" />
  <item id="w2" segmentation="p1[7:13]" />
</tier>
```