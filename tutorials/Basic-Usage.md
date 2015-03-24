
 > [[Home]] ▸ [[Tutorials]] ▸ **Basic Usage**

 This tutorial covers the basics of opening a Xigt corpus, navigating through
 its structures, and inspecting the basic relationships present in the data.
 This tutorial assumes you already have some data encoded in Xigt. If not, you
 can use one of the [example files](../tree/master/examples/).

## Reading and writing files

Xigt corpora in the XigtXML format are read in using the
[xigt.codecs.xigtxml]](Codecs#xigtxml) module. The
[load()](Codecs#codecs_xigtxml_load) function reads a corpus from an open
file:

```python
>>> from xigt.codecs import xigtxml
>>> xc = xigtxml.load(open('examples/abkhaz/abkhaz.xml'))
>>> xc
<XigtCorpus object (id: --) with 2 Igts at 0x7f9f78205c88>
```

The `xc` variable now holds the whole corpus in memory. If your corpus is very
large or you otherwise want to work with the data before the file is
completely read into memory, please see [[Advanced Reading and Writing]].

[XigtCorpus](Data-Structures#xigtcorpus) objects can be written out to an XML
file using the [dump()](Codecs#codecs_xigtxml_dump) function:

```python
>>> xigtxml.dump(open('ab.xml', 'w'), xc)
```

## Exploring the data

With the corpus loaded into memory, you can explore its structures through
[iteration](#iteration), [indexing](#indexing), or by getting the entire
[list](#list) of contained data.

##### Iteration

One of the main ways of exploring data is through iteration:

```python
>>> for igt in xc:
...     print(repr(igt))
...
<Igt object (id: i1) with 6 Tiers at 140708559845920>
<Igt object (id: i30) with 6 Tiers at 140708559845752>
```

##### Indexing

Igt can also be retrieved by list index or id:

```python
>>> xc[0]
<Igt object (id: i1) with 6 Tiers at 140708559845920>
>>> xc['i1']
<Igt object (id: i1) with 6 Tiers at 140708559845920>
```

##### List

The [igts](Data-Structures#XigtCorpus_igts) list contains all of the Igts:

```python
>>> xc.igts
[<Igt object (id: i1) with 6 Tiers at 140708559845920>,
 <Igt object (id: i30) with 6 Tiers at 140708559845752>]
```

#### Exploring corpora, IGT, and tiers

The three methods of data exploration mentioned above are available to the
[XigtCorpus](Data-Structures#xigtcorpus), [Igt](Data-Structures#igt), and
[Tier](Data-Structures#tier) classes, although the list accessor is renamed
to [tiers](Data-Structures#Igt_tiers) for Igt objects, and
[items](Data-Structures#Tier_items) for Tier objects.

```python
>>> len(xc['i1'].tiers)
6
>>> len(xc['i1'][0].items)
1
>>> for igt in xc:
...     print(repr(igt))
...     for tier in igt:
...         print('  ', repr(tier))
... 
<Igt object (id: i1) with 6 Tiers at 140708559845920>
   <Tier object (id: p; type: phrases) with 1 Items at 140708573352176>
   <Tier object (id: w; type: words) with 3 Items at 140708573352680>
   <Tier object (id: m; type: morphemes) with 8 Items at 140708573353464>
   <Tier object (id: g; type: glosses) with 9 Items at 140708573362272>
   <Tier object (id: x; type: syntax) with 5 Items at 140708573362328>
   <Tier object (id: t; type: translations) with 1 Items at 140708573368392>
<Igt object (id: i30) with 6 Tiers at 140708559845752>
   <Tier object (id: p; type: phrases) with 1 Items at 140708573369736>
   <Tier object (id: w; type: words) with 3 Items at 140708573370128>
   <Tier object (id: m; type: morphemes) with 9 Items at 140708573381296>
   <Tier object (id: g; type: glosses) with 9 Items at 140708573381352>
   <Tier object (id: x; type: syntax) with 5 Items at 140708573384096>
   <Tier object (id: t; type: translations) with 1 Items at 140708573384264>
```

#### Finding an object's container

Sometimes it is useful to find out what object contains the current object.
The [Igt](Data-Structures#igt) class has the
[corpus](Data-Structures#Igt_corpus) property, ...

```python
>>> xc['i1'].corpus
<XigtCorpus object (id: --) with 2 Igts at 140708559886768>
```

...[Tier](Data-Structures#tier) has both [corpus](Data-Structures#tier_corpus)
and [igt](Data-Structures#Tier_igt), ...

```python
>>> xc['i1']['p'].corpus
<XigtCorpus object (id: --) with 2 Igts at 140708559886768>
>>> xc['i1']['p'].igt
<Igt object (id: i1) with 6 Tiers at 140708559845920>
```

...and [Item](Data-Structures#item) has [corpus](Data-Structures#Item_corpus),
[igt](Data-Structures#Item_igt), and [tier](Data-Structures#Item_tier):

```python
>>> xc['i1']['p']['p1'].corpus
<XigtCorpus object (id: --) with 2 Igts at 140708559886768>
>>> xc['i1']['p']['p1'].igt
<Igt object (id: i1) with 6 Tiers at 140708559845920>
>>> xc['i1']['p']['p1'].tier
<Tier object (id: p; type: phrases) with 1 Items at 140708573352176>
```

## Inspecting metadata


## Following annotation alignments