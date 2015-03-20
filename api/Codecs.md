
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **Codecs**

The `xigt.codecs` package contains modules (currently only one:
[[xigtxml]]) for reading and writing Xigt corpora.

Corpora using the [Xigt Data Model](Data Model) can be stored losslessly
in a Xigt serialization format. Alternatively, corpora in another format
can be [imported](Importers) into the Xigt data model or Xigt corpora
can be [exported](Exporters) to other formats, but information may be
lost in the process.

Xigt has its canonical XML serialization format, but it is possible to
implement a [non-XML format](Alternative-Formats), e.g. in JSON or
something else.

## XigtXML


## Reading

```
load(fh, mode)
```

## Writing

```
dump(fh, xc)
```