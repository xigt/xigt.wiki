# Xigt: eXtensible Interlinear Glossed Text

Xigt is both a *data model* for representing annotations of natural
language data, as well as the canonical XML serialization of this data
model. The kind of data Xigt is intended to encode is primarily
[interlinear glossed text](http://en.wikipedia.org/wiki/Interlinear_gloss),
although other kinds of data are possible.

The main features of Xigt are:

* simple, predictable data structure
* alignment across tiers by reference via [alignment expressions](AlignmentExpressions)
* lean but versatile schema for standard data
* easily extensible for other kinds of data

## Xigt Data

* [Data Model and XML Format](Data Model)
* [Alignment Expressions](Alignment Expressions)
* [Basic Schema](Basic Schema)
* [Schema Extensions](Schema Extensions)
* [Alternative Formats](Alternative Formats)

## API Reference

* [`xigt.codecs` - Reading And Writing Xigt Corpora](api/xigt.codecs)
* [`xigt.model` - Working with data structures](api/xigt.model)
* [`xigt.ref` - Working with references](api/xigt.ref)
* [`xigt.query` - Functions for querying data](api/xigt.query)
* [`xigt.importers` - Importing From Other Formats](api/xigt.importers)
* [`xigt.exporters` - Exporting To Other Formats](api/xigt.exporters)

## Theoretical Concerns

* [Properties of IGT Alignment Structures](IGT Structural Properties)

## Tutorials

* [Running Statistics Over A Xigt Corpus](Running Statistics Over A Xigt Corpus)

## See Also...

* The [README](../tree/master/README.md)
* Some [examples](../tree/master/examples/)
* A [Xigt Editor](https://github.com/glenn-slayden/igt-editor) for Windows

