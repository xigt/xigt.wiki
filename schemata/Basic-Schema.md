
 > [[Home]] ▸ [[Introduction]] ▸ **Basic Schema**


The [basic (i.e. non-extended) Xigt schema](../master/schema/xigt.rnc)
contains useful defaults for common kinds of IGT instances. It defines
the basic [tier types](#tiertypes) and [metadata types](#metadata).

# Tier types

## phrases

```xml
<tier id="..." type="phrases">...</tier>
```

The `phrases` tier is for encoding a list of sentences for an IGT
instance. Usually the list only has one item on it, but some instances
may have more than one (alternatives, grammatical/ungrammatical
versions, etc.).

**Tier Constraints**

None.

**Item Constraints**

Introduces optional item types `original` and `transliteration`, which
may be used to distinguish phrases in the original orthography versus a
transliteration. There are no other constraints associated with these
item types.

**Examples**

Basic:

```xml
<tier id="p" type="phrases">
  <item id="p1">O Pedro baixou a bola.</item>
</tier>
```

With optional item types:

```xml
<tier id="p" type="phrases">
  <item id="p1" type="original">犬が３匹吠えた。</item>
  <item id="p2" type="transliteration">inuga sanbiki hoeta</item>
</tier>
```

## words

```xml
<tier id="..." type="words">...</tier>
```

The `words` tier encodes tokenized words, perhaps taken from a
[phrase](#phrase) tier.

**Tier Constraints**

None.

**Item Constraints**

None.

**Examples**

With explicit content:

```xml
<tier id="w" type="words">
  <item id="w1">O</item>
  <item id="w2">Pedro</item>
  <item id="w3">baixou</item>
  <item id="w4">a</item>
  <item id="w5">bola</item>
</tier>
```

[Segmenting](#Data Model#segmentation) a [phrase](#phrases) item (this
is nearly equivalent to the above, but makes the alignment of words and
the phrase explicit):

```xml
<tier id="w" type="words" segmentation="p">
  <item id="w1" segmentation="p1[0:1]"/>
  <item id="w2" segmentation="p1[2:7]"/>
  <item id="w3" segmentation="p1[8:14]"/>
  <item id="w4" segmentation="p1[15:16]"/>
  <item id="w5" segmentation="p1[17:21]"/>
</tier>
```

## morphemes

```xml
<tier id="..." type="morphemes">...</tier>
```

The `morphemes` tier encodes sub-word items, generally called
"morphemes" (but may also contain non-morpheme sub-word tokens).

**Tier Constraints**

None.

**Item Constraints**

Introduces optional item types `affix` and `clitic`, which can be used
to show what kind of morpheme a token is. No other constraints are
introduced.

**Examples**

With explicit content:

```xml
<tier id="m" type="morphemes">
  <item id="m1">O</item>
  <item id="m2">Pedro</item>
  <item id="m3">bai</item>
  <item id="m4">-xou</item>
  <item id="m5">a</item>
  <item id="m6">bola</item>
</tier>
```

[Segmenting](#Data Model#segmentation) [word](#word) items. Note how
item `m4` segments `w3` to establish the alignment, but then provides
explicit content so there's a hyphen to show the direction of attachment
(but, of course, you may choose to do it differently).

```xml
<tier id="m" type="morphemes" segmentation="w">
  <item id="m1" segmentation="w1"/>
  <item id="m2" segmentation="w2"/>
  <item id="m3" segmentation="w3[0:3]"/>
  <item id="m4" segmentation="w3[4:6]">-xou</item>
  <item id="m5" segmentation="w4"/>
  <item id="m6" segmentation="w5"/>
</tier>
```

## glosses

```xml
<tier id="..." type="glosses">...</tier>
```

The `glosses` tier is used to align gloss grams to
[morphemes](#morphemes), [words](#words), [phrases](#phrases), or
perhaps some other tier. It is generally the first (in the normal
ordering of a standard IGT instance) that doesn't segment the tier it
annotates. The [alignment](Data Model#alignment) attribute is therefore
more likely to be used here.

**Tier Constraints**

None.

**Item Constraints**

Introduces the item types `leipzig` and `lexeme`, which may be used to
show if a gloss gram belongs to the list of standard abbreviations in
the [Leipzig Glossing Rules](http://www.eva.mpg.de/lingua/resources/glossing-rules.php)
(LGR), or if the gram is a lexeme in the language of the gloss line,
respectively.

**Examples**

Aligning glosses to morphemes. Note that multiple glosses can align to
the same morpheme (e.g. for portmanteau).

```xml
<tier id="m" type="glosses" alignment="m">
  <item id="g1" alignment="m1">the</item>
  <item id="g2" alignment="m1">M</item>
  <item id="g3" alignment="m1">SG</item>
  <item id="g4" alignment="m2">Pedro</item>
  <item id="g5" alignment="m3">lower</item>
  <item id="g6" alignment="m4">PST</item>
  <item id="g7" alignment="m4">IND</item>
  <item id="g8" alignment="m4">3</item>
  <item id="g9" alignment="m4">SG</item>
  <item id="g10" alignment="m5">the</item>
  <item id="g11" alignment="m5">F</item>
  <item id="g12" alignment="m5">SG</item>
  <item id="g13" alignment="m6">ball</item>
  <item id="g14" alignment="m6">F</item>
  <item id="g15" alignment="m6">SG</item>
</tier>
```

In the example above, one may choose to select item types, such as:

```xml
<item id="g1" type="lexeme" alignment="m1">the</item>
<item id="g2" type="leipzig" alignment="m1">M</item>
...
```


## translations

```xml
<tier id="..." type="translations">...</tier>
```

The `translations` tier is much like the [phrases](#phrases) tier in
that its items represent a list of sentences rather than tokens. Items
in a translations tier may be aligned to an item in a
[phrases](#phrases) tier, since the translation is a kind of annotation
of the original sentence (rather than of the glosses or words).

**Tier Constraints**

None.

**Item Constraints**

None.

**Examples**

```xml
<tier id="t" type="translations" alignment="p">
  <item id="t1" alignment="p1">Pedro calmed down.</item>
  <item id="t2" alignment="p1">Pedro lowered the ball.</item>
</tier>
```

# Metadata

`xigt-meta`

## language

## date

## author

## source

## comment