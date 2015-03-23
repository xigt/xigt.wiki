
 > [[Home]] ▸ **API Reference**

The Xigt Python package contains modules in the [core API](#coremodules)
as well as some [extra](#extramodulesandexecutables) functionality that
is included for convenience. All modules and sub-packages are under the
`xigt` namespace.

## Core Modules

* [xigt.codecs](Codecs) - Reading And Writing Xigt Corpora
* [xigt.model](Data Structures) - Working with data structures
* [xigt.ref](References) - Working with references
* [xigt.query](Queries) - Functions for querying data

## Extra Modules and Executables

* [xigt.importers](Importers) - Importing From Other Formats
* [xigt.exporters](Exporters) - Exporting To Other Formats

## Creating Alternative Implementations of the Xigt API

The Python implementation of the Xigt API described here is the official
implementation, but other implementations are encouraged. For these
alternative implementations, the following should be provided at a minimum:

* the [XigtXML codec](Codecs#xigtxml)
* a model of the [data structures](Data-Structures) (including methods for
  iterating over data containers, retrieving attributes, etc.)
* a method for [resolving](References#resolve) [[Alignment Expressions]]
* the algorithm for getting the [value](Data-Structures#Item_value) of an
  [Item](Data-Structures#item)

It is recommended, but not necessary, to provide additional functions for
navigating the data or interpreting references, like the following:

* [ids()](References#ids)
* [referents()](References#referents)
* [referrers()](References#referrers)
* [ancestors()](Queries#ancestors)
* [descendants()](Queries#descendants)

Any other functionality is optional.