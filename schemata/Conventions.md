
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

1. For ids enumerating objects with numbers, start from 1, not 0.
2. Igt objects should have an "i_X_" or "igt_X_" id, where _X_ is an
   incrementing integer (e.g. "i2", "igt3"). It is fine to have some kind of
   delimited category for alternative constructions or something similar, e.g.
   "i2-a" and "i2-b".
3. Tier ids should just be a letter, ideally an abbreviation of the tier type.
   For instance, a "phrases" tier would have an id of "p", a glosses tier an
   id of "g".
	* Sometimes multiple letters are needed to avoid clashing, but try to keep
      it mnemonic. For example, "p" for "part of speech" would clash with the
      id for "phrases", so "pos" would be a better choice.
    * Sometimes you may have the same kind of tier twice in an IGT, such as a
      "words" tier segmenting the "phrases" and another segmenting the
      "translations". In this case, the aligned tier id can be prepended to
      one or both (e.g. "pw" or just "w" for phrase words, and "tw" for
      translation words).
    * There may also be more than one phrase and there is a "words" tier for
      each. In this case, the item ids could be prepended, such as "p1w" and
      "p2w" (a hyphen may make it clearer: "p1-w" and "p2-w").
    * In any case the id should make it clear what the tier contains or
      annotates, and the id should end with a letter (see below).
4. Item ids should take the id of their tier and add an integer. The second
   item in a "morphemes" tier would thus be "m2". The first item of a "words"
   tier that annotates the second "phrases" item may be "p2-w1" (although
   this is a special case; see above). It may be useful to give an idea of the
   alignment structure in the id. For example, the second gloss of the third
   morpheme of the first word may have an id like "g1.3.2" instead of "g6" or
   something similarly opaque.

It is important to note that id names have no bearing on the interpretation of
an IGT, but they do help humans understand the data better.
