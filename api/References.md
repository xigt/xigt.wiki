
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **References**

Xigt's relatively [flat structure](Data-Model) makes references an important
way of showing the structure in IGT data. There are three
[types of references](#referencetypes): a simple [IdRef](#idref) which refers
to a single [id], an [IdRefs](#reflist) which refers to a space-separated list
of ids, and [alignment expressions](#alignmentexpression) which can handle
more complex references. Various [functions](#functions) are provided by the
API for interpreting and resolving references.

## Reference Types

### IdRef

Refers to a single [id].

See also the [format definition](Data-Model#idref) in the data model.

### IdRefs

Refers to a single [id].

See also the [format definition](Data-Model#idrefs) in the data model.

### Alignment Expression

An [alignment expression](Alignment-Expression) refers to one or more
[ids](Data-Structures#AttributeBearer_id) and can select sub-spans of content
from the [Items](Data-Structures#item) referred by each id. Items are the only
data structure that may use or be the target of an alignment expression.

See also the [format definition](Data-Model#algnexpr) in the data model.

## Functions

### Interpretive functions

<a name="resolve" href="References#resolve">#</a>
ref.**resolve**(_expression_, _container_)

Resolve and return the content referenced by _expression_.
[Ids](Data-Structures#AttributeBearer_id) in _expression_ must be contained
in _container_. Resolution gets content, not data structures, implying that
the targets must be [Items](Data-Structures#item).

<a name="selections" href="References#selections">#</a>
ref.**selections**(_expression_)

Return the **selections** given in _expression_. A selection is a tuple of
([id], [spans][#span]). If there are no spans (i.e. just an id) in
_expression_, the spans in the tuple will be _None_.

<a name="spans" href="References#spans">#</a>
ref.**spans**(_expression_)

<a name="targets" href="References#targets">#</a>
ref.**targets**(_ids_, _igt_)

### String functions

<a name="ids" href="References#ids">#</a>
ref.**ids**(_expression_)

Return the [Ids][id] within _expression_.

<a name="expand" href="References#expand">#</a>
ref.**expand**(_expression_)

Return an expanded expression that lists each span separately.

```python
>>> ref.expand('a1[3:5+6:7]')
'a1[3:5]+a1[6:7]'
```

<a name="compress" href="References#compress">#</a>
ref.**compress**(_expression_)

Return a compressed expression that groups adjacent spans with the same [id].

```python
>>> ref.compress('a1[3:5]+a1[6:7]')
'a1[3:5+6:7]'
```

<a name="selection_split" href="References#selection_split">#</a>
ref.**selection_split**(_expression_, _keep_delimiters=True_)

Return the list of selections in _expression_. When _keep_delimiters_ is True,
the delimiters between selections remain as list items.

```python
>>> ref.selection_split('a1[3:5]+a2[1:2+3:4]')
['a1[3:5]', '+', 'a2[1:2+3:4]']
>>> ref.selection_split('a1[3:5]+a2[1:2+3:4]', keep_delimiters=False)
['a1[3:5]', 'a2[1:2+3:4]']

```

<a name="span_split" href="References#span_split">#</a>
ref.**span_split**(_expression_, _keep_delimiters=True_)

Return the list of spans in _expression_. When _keep_delimiters_ is True,
the delimiters between spans remain as list items.

```python
>>> ref.span_split('a1[3:5]+a2[1:2+3:4]')
['a1[3:5]', '+', 'a2[1:2]', '+', 'a2[3:4]']
>>> ref.span_split('a1[3:5]+a2[1:2+3:4]', keep_delimiters=False)
['a1[3:5]', 'a2[1:2], 'a2[3:4]']

```

[id]: Data-Structures#AttributeBearer_id