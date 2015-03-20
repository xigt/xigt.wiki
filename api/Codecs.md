
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **Codecs**

# `xigt.codecs` - Reading/Writing Xigt Corpora

Corpora using the [Xigt Data Model](Data Model) can be stored losslessly
in a Xigt serialization format. Alternatively, corpora in another format
can be [imported](Importing From Other Formats) into the Xigt data model
or Xigt corpora can be [exported](Exporting to Other Formats) to other
formats, but information may be lost in the process.

Xigt has its canonical XML serialization format, but it is possible to
implement a [non-XML format](Alternative-Formats), e.g. in JSON or
something else.

## Reading

```
load(fh, mode)
```

## Writing

```
dump(fh, xc)
```