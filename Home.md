## Xigt: eXtensible Interlinear Glossed Text

Xigt is both a *data model* for representing annotations of natural
language data, as well as the canonical XML serialization of this data
model. The kind of data Xigt is intended to encode is primarily
[interlinear glossed text](http://en.wikipedia.org/wiki/Interlinear_gloss),
although other kinds of data are possible.

The main features of Xigt are:

* simple, predictable data structure
* alignment across tiers by reference via [alignment expressions](Alignment-Expressions)
* lean but versatile schema for standard data
* easily extensible for other kinds of data

### Documentation

* [[Introduction]] - the Xigt data model and formats
* [[Schemata]] - the default schema and schema extensions
* [[API Reference]] - the Python API for working with Xigt corpora
* [[Tutorials]] - practical working examples and instructions

### See Also...

* The [README](../tree/master/README.md)
* Some [examples](../tree/master/examples/)
* [INTENT](https://bitbucket.com/ryageo/intent) - IGT enrichment using Xigt
* A [Xigt Editor](https://github.com/glenn-slayden/igt-editor) for Windows
