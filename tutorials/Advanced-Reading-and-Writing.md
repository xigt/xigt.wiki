
 > [[Home]] ▸ [[Tutorials]] ▸ **Advanced Reading and Writing**

The [[Basic Usage]] tutorial explains how to read a Xigt corpus fully into
memory, however some corpora are very large, or are being read over a slow
network connection, or are being used in a pipeline, and for these use cases
it is often better to read the corpus in one IGT at a time. The
[load()](Codecs#codecs_xigtxml_load) function can take a `mode` argument to
enable this kind of behavior. The default value of `mode` is "full", which
reads the whole corpus into memory at once. The other two values,
"incremental" and "transient", both read in one IGT at a time, but differ
slightly in how the data is stored after it is read.

### Note on random-access

When a corpus is read with the mode set to "incremental" or "transient", the
[Igt](Data-Structures#igt) objects are obtained by iterating over the corpus,
and random-access through [XigtCorpus.igts](Data-Structures#XigtCorpus_igts)
or [XigtCorpus.get()](Data-Structures#XigtCorpus_get) will not work. Also,
functions that work with the IGT list will be inaccurate, such as `len()`.
With "incremental", they become available for random-access after
being read through iteration, while with "transient" they are not available
for random-access at all. Methods that change the contents of the corpus,
such as [XigtCorpus.append()](Data-Structures#XigtCorpus_append) or
[XigtCorpus.insert()](Data-Structures#XigtCorpus_insert), should be avoided
as their effects would not be clear.

## Reading Incrementally

When a Xigt corpus is read incrementally, it reads one IGT at a time, and the
IGT is stored in the [XigtCorpus](Data-Structures#xigtcorpus). For example,
the [Abkhaz example](../tree/master/examples/abkhaz/abkhaz.xml) has two items
on it:

```python
>>> from xigt.codecs import xigtxml
>>> xc = xigtxml.load(open('examples/abkhaz/abkhaz.xml'), mode='incremental')
>>> len(xc)
0
>>> next(iter(xc))
<Igt object (id: i1) with 6 Tiers at 0x7f9f77119668>
>>> len(xc)
1
>>> next(iter(xc))
<Igt object (id: i30) with 6 Tiers at 0x7f9f78205b38>
>>> len(xc)
2
>>> next(iter(xc))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
>>> len(xc)
2
>>> xc[-1]
<Igt object (id: i30) with 6 Tiers at 0x7f9f78205b38>
```

## Reading Transiently

A Xigt corpus read transiently will read one IGT at a time, but it will not
be stored in the [XigtCorpus](Data-Structures#xigtcorpus). That is, each IGT
will be returned when iterating through the corpus, but upon the next
iteration it will be discarded unless the user stores it in some other way.

```python
>>> xc = xigtxml.load(open('examples/abkhaz/abkhaz.xml'), mode='transient')
>>> len(xc)
0
>>> next(iter(xc))
<Igt object (id: i1) with 6 Tiers at 0x7f9f76f507f0>
>>> len(xc)
0
>>> next(iter(xc))
<Igt object (id: i30) with 6 Tiers at 0x7f9f7814f080>
>>> len(xc)
0
>>> next(iter(xc))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
>>> len(xc)
0
>>> xc[-1]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/goodmami/repos/xigt/xigt/core.py", line 50, in __getitem__
    return self._list[obj_id]
IndexError: list index out of range
```