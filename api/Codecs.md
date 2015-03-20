
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **Codecs**

The `xigt.codecs` package contains modules (currently only one:
[[#xigtxml]]) for reading and writing Xigt corpora.

Corpora using the [Xigt Data Model](Data Model) can be stored losslessly
in a Xigt serialization format. Alternatively, corpora in another format
can be [imported](Importers) into the Xigt data model or Xigt corpora
can be [exported](Exporters) to other formats, but information may be
lost in the process.

While currently there is only the [XML](#xigtxml) format, it is possible to
implement a [non-XML format](Alternative-Formats), e.g. in JSON or
something else. Codecs should generally follow Python's
[pickle API](https://docs.python.org/3/library/pickle.html) and implement
`load()`, `loads()`, `dump()`, and `dumps()` functions.


## XigtXML

XigtXML is the canonical format for encoding Xigt data.


### Reading

XigtXML data can be loaded from a file on disk or streamed (e.g. through a
pipeline). The [load()](#codecs_xigtxml_load) function is able to read a
corpus incrementally, which can be useful for very large files.

<a name="codecs_xigtxml_load" href="Codecs#codecs_xigtxml_load">#</a>
codecs.xigtxml.**load**(_fh_, _mode='full'_)

Return a [[XigtCorpus]] loaded from the file object _fh_, which could be from
a file on disk, or a stream like `sys.stdin`. The optional _mode_ parameter
determines how the file will be loaded, with possible values as follows:

|    _mode_     | description |
| ------------- | ----------- |
| `full`        | load the entire corpus into memory |
| `incremental` | load one [[Igt]] upon iteration and store it in memory |
| `transient`   | load one [[Igt]] upon iteration, but don't store it |

Both the incremental and transient modes allow code to begin working with
[Igts][Igt] as soon as they are read. The transient mode does not keep the
loaded Igts in memory after it has read them, so you can read through an
entire corpus with near-constant memory usage.

<a name="codecs_xigtxml_loads" href="Codecs#codecs_xigtxml_loads">#</a>
codecs.xigtxml.**loads**(_s_)

Return a [[XigtCorpus]] loaded from the string _s_. Otherwise this is the same
as [load()](#codecs_xigtxml_load) with the default _mode='full'_ parameter.


### Writing

<a name="codecs_xigtxml_dump" href="Codecs#codecs_xigtxml_dump">#</a>
codecs.xigtxml.**dump**(_fh_, _xc_, _encoding='utf-8'_, _indent=2_)

Write the [[XigtCorpus]] _xc_ to the file object _fh_, which could be a file
on disk, or a stream like `sys.stdout`. The optional _encoding_ parameter
determines the character encoding to use for the data and, for all values
except `unicode`, outputs an XML encoding declaration (e.g.
`<?xml version="1.0" encoding="utf-8"?>`).

The optional parameter _indent_ determines if the XML is to be pretty-printed.
Any non-zero integer value will result in newlines after each element.
The default value of 2 indents each level by two spaces. All levels are
de-indented by 2 spaces (regardless of any non-zero value of _indent_) so that
`<igt>` elements begin at column 0 for the default case. For example, when
_indent_ is 4, the `<igt>` elements begin at column 2, `<tier>` elements
begin at column 6, etc.

<a name="codecs_xigtxml_dumps" href="Codecs#codecs_xigtxml_dumps">#</a>
codecs.xigtxml.**dumps**(_xc_, _encoding='unicode'_, _indent=2_)

Return a string representation of the [[XigtCorpus]] _xc_. The default
encoding is `unicode`, which means an XML encoding declaration will not be
printed. Otherwise, this is similar to [dump()](#codecs_xigtxml_dump).

[XigtCorpus]: Data-Structures#xigtcorpus
[Igt]: Data-Structures#igt