
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **References**

Xigt's relatively [flat structure](Data-Model) makes references an important
way of showing the structure in IGT data. There are three
[types of references](#referencetypes): a simple [IdRef](#idref) which refers
to a single [id](Data-Structures#AttributeBearer_id), an [IdRefs](#reflist)
which refers to a space-separated lits of ids, and
[alignment expressions](#alignmentexpression) which can handle more complex
references. Various [functions](#functions) are provided by the API for
interpreting and resolving references.

## Reference Types

### IdRef

Refers to a single [id](Data-Structures#AttributeBearer_id).

See also the [format definition](Data-Model#idref) in the data model.

### IdRefs

Refers to a single [id](Data-Structures#AttributeBearer_id).

See also the [format definition](Data-Model#idrefs) in the data model.

### Alignment Expression

An [alignment expression](Alignment-Expression) refers to one or more
[ids](Data-Structures#AttributeBearer_id) and can select sub-spans of content
from the [Items](Data-Structures#item) referred by each id. Items are the only
data structure that may use or be the target of an alignment expression.

See also the [format definition](Data-Model#algnexpr) in the data model.

## Functions

<a name="resolve" href="References#resolve">#</a>
ref.**resolve**(_expression_, _container_)

<a name="ids" href="References#ids">#</a>
ref.**ids**(_expression_)

<a name="selections" href="References#selections">#</a>
ref.**selections**(_expression_)

<a name="spans" href="References#spans">#</a>
ref.**spans**(_expression_)

<a name="targets" href="References#targets">#</a>
ref.**targets**(_ids_, _igt_)
