
 > [[Home]] ▸ [[API Reference]] ▸ **References**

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

Refers to one or more space-delimited [ids][id].

See also the [format definition](Data-Model#idrefs) in the data model.

### Alignment Expression

An [alignment expression](Alignment-Expression) refers to one or more
[Items](Data-Structures#item) by their [ids][id] and can select sub-spans
of content from the items. Items are the only
data structure that may use or be a referent of an alignment expression.

See also the [format definition](Data-Model#algnexpr) in the data model.

## Functions

### Interpretive functions

<a name="resolve" href="References#resolve">#</a>
ref.**resolve**(_container_, _expression_)

Resolve and return the content referenced by _expression_. [Ids][id] in
_expression_ must be contained in _container_. Resolution gets content, not
data structures, implying that the referents must be
[Items](Data-Structures#item).

<a name="referents" href="References#referents">#</a>
ref.**referents**(_igt_, _id_)

Get ids referred by the object denoted by _id_.

<a name="referrers" href="References#referrers">#</a>
ref.**referrers**(_igt_, _id_)

Get ids denoting objects that refer to _id_.

<a name="dereference" href="References#dereference">#</a>
ref.**dereference**(_obj_, _refattr_)

Return the object referred by the first (possibly only) [Id][id] in _refattr_,
where _refattr_ exists on _obj_ and the referred object is contained by the
[Igt][igt] of _obj_. Raises a XigtLookupError if _obj_ has no Igt.

<a name="dereference_all" href="References#dereference_all">#</a>
ref.**dereference_all**(_obj_, _refattr_)

Return all objects referred by the [Ids][id] in _refattr_, where _refattr_
exists on _obj_ and the referred objects are contained by the [Igt][igt] of
_obj_. Raises a XigtLookupError if _obj_ has no Igt.


### String functions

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

<a name="selections" href="References#selections">#</a>
ref.**selections**(_expression_, _keep_delimiters=True_)

Return the list of selections in _expression_. When _keep_delimiters_ is True,
the delimiters between selections remain as list items.

```python
>>> ref.selections('a1[3:5]+a2[1:2+3:4]')
['a1[3:5]', '+', 'a2[1:2+3:4]']
>>> ref.selections('a1[3:5]+a2[1:2+3:4]', keep_delimiters=False)
['a1[3:5]', 'a2[1:2+3:4]']

```

When the delimiters are kept, an equivalent expression can be formed by
joining the result: `''.join(ref.selections(expr))`.

<a name="spans" href="References#spans">#</a>
ref.**spans**(_expression_, _keep_delimiters=True_)

Return the list of spans in _expression_. When _keep_delimiters_ is True,
the delimiters between spans remain as list items.

```python
>>> ref.spans('a1[3:5]+a2[1:2+3:4]')
['a1[3:5]', '+', 'a2[1:2]', '+', 'a2[3:4]']
>>> ref.spans('a1[3:5]+a2[1:2+3:4]', keep_delimiters=False)
['a1[3:5]', 'a2[1:2]', 'a2[3:4]']

```

When the delimiters are kept, an equivalent expression can be formed by
joining the result: `''.join(ref.spans(expr))`.

<a name="ids" href="References#ids">#</a>
ref.**ids**(_expression_)

Return the list of [Ids][id] within _expression_. One id will be returned for
every selection, even if the same id is used sequentially.

```python
>>> ref.ids('a1[3:5]+a2[1:2+3:4],a2[5:6],a3')
['a1', 'a2', 'a2', 'a3']
>>> ref.ids('a1 a2  a3')
['a1', 'a2', 'a3']

```


[id]: Data-Structures#AttributeBearer_id
[igt]: Data-Structures#igt