
 > [[Home]] ▸ [[API Reference]] ▸ **Queries**

The [xigt.ref](References) module (see [[References]]) describes the basic
mechanics of resolving references in Xigt data, but often a more complex query
is needed. For instance, it may be useful to know what 
[word](Basic-Schema#words) a [gloss](Basic-Schema#glosses) came from, and the
[morphemes](Basic-Schema#morphemes) (which align to words and which the
glosses align to) are unimportant. Similarly, it may be useful to know what
set of glosses align to a particular word. The **xigt.query** module provides
functions for executing these queries.

<a name="ancestors" href="Queries#ancestors">#</a>
query.**ancestors**(_obj_, _refattrs=('alignment', 'segmentation')_)

Iteratively find referent ancestors of _obj_ using the first available
reference attribute in _refattrs_, in order, yielding tuples of
(**srctier**, **refattr**, **reftier**, **refitems**). For example, consider
the [basic Korean example](../tree/master/examples/odin/kor.xml):

```python
>>> xc = xigtxml.load(open('examples/odin/kor.xml'))
>>> gloss_tier = xc[0]['g']
>>> gloss_item = gloss_tier[0]
>>> for (srctier, refattr, reftier, refitems) in ancestors(gloss_item):
...     print(srctier.id, refattr, reftier.id, [i.id for i in refitems])
... 
g alignment m ['w1.m1']
m segmentation w ['w1']
w segmentation p ['p1']
>>> for (srctier, refattr, reftier, refitems) in ancestors(gloss_tier):
...     print(srctier.id, refattr, reftier.id, [i.id for i in refitems])
...
g alignment m ['w1.m1', 'w1.m2', 'w2.m1', 'w2.m2', 'w3.m1', 'w3.m2', 'w4.m1', 'w4.m2', 'w4.m3', 'w4.m4']
m segmentation w ['w1', 'w2', 'w3', 'w4']
w segmentation p ['p1']
```

Some more detail:

Before the first iteration, select a tier and a list of items. If _obj_ is an
[Item](Data-Structures#item), then the tier is `obj.tier` and the item list is
`[obj]`. If _obj_ is a [Tier](Data-Structures#tier), then the tier is `obj`
and the item list is `obj.items`. **srctier** is set to the selected tier.

At each iteration, look for the first reference attribute in _refattrs_ that
is specified on the tier. Once found, **refattr** is set to the reference
attribute name and **reftier** is set to the tier referred by
`tier.attributes[refattr]`. **refitems** is the list of items on **reftier**
that are referenced by items in the selected item list using **refattr**.
**refitems** only includes each referenced item once.

The tuple of (**srctier**, **refattr**, **reftier**, **refitems**) is yielded,
then the selected tier is reset to **reftier**, the selected item list is
reset to **refitems**, and the next iteration begins. This repeats until there
are no more reference attributes to follow.

<a name="descendants" href="Queries#descendants">#</a>
query.**descendants**(_obj_, _refattrs=('segmentation', 'alignment')_, _follow='first'_)

Iteratively find referrer descendants of _obj_ using the reference attributes
in _refattrs_, in order, yielding tuples of (**srctier**, **refattr**,
**reftier**, **refitems**). For example, consider the
[basic Korean example](../tree/master/examples/odin/kor.xml):

```python
>>> xc = xigtxml.load(open('examples/odin/kor.xml'))
>>> words_tier = xc[0]['p']
>>> words_item = words_tier[0]
>>> for (srctier, refattr, reftier, refitems) in ancestors(words_item):
...     print(srctier.id, refattr, reftier.id, [i.id for i in refitems])
... 
w segmentation m ['w1.m1', 'w1.m2']
m alignment g ['w1.g1', 'w1.g2']
>>> for (srctier, refattr, reftier, refitems) in ancestors(words_tier):
...     print(srctier.id, refattr, reftier.id, [i.id for i in refitems])
...
w segmentation m ['w1.m1', 'w1.m2', 'w2.m1', 'w2.m2', 'w3.m1', 'w3.m2', 'w4.m1', 'w4.m2', 'w4.m3', 'w4.m4']
m alignment g ['w1.g1', 'w1.g2', 'w2.g1', 'w2.g2', 'w3.g1', 'w3.g2', 'w4.g1', 'w4.g2', 'w4.g3', 'w4.g4']
```
