
 > [[Home]] ▸ [[API Reference]] ▸ **Data Structures**

The six data structures in the Xigt [[Data Model]] are eponymously
represented in the API: [XigtCorpus](#xigtcorpus), [Igt](#igt),
[Tier](#tier), [Item](#item), [Metadata](#metadata), and [Meta](#meta).
However, often several structures share properties and/or methods,
so for convenience their details are described once in the
[list of mixins](#mixins): [Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer), and
[MetadataBearer](#metadatabearer).

## Data Structures


### XigtCorpus

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**XigtCorpus**(_id=None_, _attributes=None_, _metadata=None_, _igts=None_, _mode=None_)

##### Members and Properties

<a name="XigtCorpus_igts" href="Data-Structures#XigtCorpus_igts">#</a>
XigtCorpus.**igts**

An accessor to the contained [list](#Container) of [Igts](#igt).

<a name="XigtCorpus_id" href="Data-Structures#XigtCorpus_id">#</a>
XigtCorpus.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="XigtCorpus_attributes" href="Data-Structures#XigtCorpus_attributes">#</a>
XigtCorpus.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

<a name="XigtCorpus_metadata" href="Data-Structures#XigtCorpus_metadata">#</a>
XigtCorpus.**metadata**
<br/>&emsp;&emsp;(see [MetadataBearer.**metadata**](#MetadataBearer_metadata))

##### Methods

<a name="XigtCorpus_get" href="Data-Structures#XigtCorpus_get">#</a>
XigtCorpus.**get**(_obj_id_, _default=None_)
<br/>&emsp;&emsp;(see [Container.get](#Container_get))

<a name="XigtCorpus_append" href="Data-Structures#XigtCorpus_append">#</a>
XigtCorpus.**append**(_obj_)
<br/>&emsp;&emsp;(see [Container.append](#Container_append))

<a name="XigtCorpus_insert" href="Data-Structures#XigtCorpus_insert">#</a>
XigtCorpus.**insert**(_i_, _obj_)
<br/>&emsp;&emsp;(see [Container.insert](#Container_insert))

<a name="XigtCorpus_extend" href="Data-Structures#XigtCorpus_extend">#</a>
XigtCorpus.**extend**(_objs_)
<br/>&emsp;&emsp;(see [Container.extend](#Container_extend))

<a name="XigtCorpus_clear" href="Data-Structures#XigtCorpus_clear">#</a>
XigtCorpus.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#Container_clear))

<a name="XigtCorpus_get_attribute" href="Data-Structures#XigtCorpus_get_attribute">#</a>
XigtCorpus.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


### Igt

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**Igt**(_id=None_, _type=None_, _attributes=None_, _metadata=None_, _tiers=None_, _corpus=None_)

##### Members and Properties

<a name="Igt_tiers" href="Data-Structures#Igt_tiers">#</a>
Igt.**tiers**

An accessor to the contained [list](#Container) of [Tiers](#tier).

<a name="Igt_id" href="Data-Structures#Igt_id">#</a>
Igt.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="Igt_attributes" href="Data-Structures#Igt_attributes">#</a>
Igt.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

<a name="Igt_metadata" href="Data-Structures#Igt_metadata">#</a>
Igt.**metadata**
<br/>&emsp;&emsp;(see [MetadataBearer.**metadata**](#MetadataBearer_metadata))

##### Methods

<a name="Igt_get_item" href="Data-Structures#Igt_get_item">#</a>
Igt.**get_item**(_item_id_, _default=None_)

Return the [Item](#item) in the [Igt](#igt) whose [id](#AttributeBearer_id) is
_item_id_. Since all Items must have a unique id within the Igt, they can be
indexed at the Igt-level.

<a name="Igt_get_any" href="Data-Structures#Igt_get_any">#</a>
Igt.**get_any**(_obj_id_, _default=None_)

Return the [Item](#item) or [Tier](#tier) in the [Igt](#igt) whose
[id](#AttributeBearer_id) is _obj_id_. This is useful if it is unknown or
ambiguous whether the referred object is an Item or Tier, otherwise, the
[get_item()](Data-Structures#Igt_get_any) or [get()](Data-Structures#Igt_get)
methods are better.

This is equivalent to:

```python
igt.get(obj_id, default=igt.get_item(obj_id, default=default))
```

<a name="Igt_get" href="Data-Structures#Igt_get">#</a>
Igt.**get**(_obj_id_, _default=None_)
<br/>&emsp;&emsp;(see [Container.get](#Container_get))

<a name="Igt_append" href="Data-Structures#Igt_append">#</a>
Igt.**append**(_obj_)
<br/>&emsp;&emsp;(see [Container.append](#Container_append))

<a name="Igt_insert" href="Data-Structures#Igt_insert">#</a>
Igt.**insert**(_i_, _obj_)
<br/>&emsp;&emsp;(see [Container.insert](#Container_insert))

<a name="Igt_extend" href="Data-Structures#Igt_extend">#</a>
Igt.**extend**(_objs_)
<br/>&emsp;&emsp;(see [Container.extend](#Container_extend))

<a name="Igt_clear" href="Data-Structures#Igt_clear">#</a>
Igt.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#Container_clear))

<a name="Igt_get_attribute" href="Data-Structures#Igt_get_attribute">#</a>
Igt.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


### Tier

([Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer),
[MetadataBearer](#metadatabearer))

**Tier**(_id=None_, _type=None_, _alignment=None_, _content=None_, _segmentation=None_, _attributes=None_, _metadata=None_, _items=None_, _igt=None_)

##### Members and Properties

<a name="Tier_items" href="Data-Structures#Tier_items">#</a>
Tier.**items**

An accessor to the contained [list](#Container) of [Items](#item).

<a name="Tier_id" href="Data-Structures#Tier_id">#</a>
Tier.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="Tier_type" href="Data-Structures#Tier_type">#</a>
Tier.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#AttributeBearer_type))

<a name="Tier_attributes" href="Data-Structures#Tier_attributes">#</a>
Tier.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

<a name="Tier_alignment" href="Data-Structures#Tier_alignment">#</a>
Tier.**alignment**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**alignment**](#ReferenceAttributeBearer_alignment))

<a name="Tier_content" href="Data-Structures#Tier_content">#</a>
Tier.**content**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**content**](#ReferenceAttributeBearer_content))

<a name="Tier_segmentation" href="Data-Structures#Tier_segmentation">#</a>
Tier.**segmentation**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**segmentation**](#ReferenceAttributeBearer_segmentation))

<a name="Tier_metadata" href="Data-Structures#Tier_metadata">#</a>
Tier.**metadata**
<br/>&emsp;&emsp;(see [MetadataBearer.**metadata**](#MetadataBearer_metadata))

##### Methods

<a name="Tier_get" href="Data-Structures#Tier_get">#</a>
Tier.**get**(_obj_id_, _default=None_)
<br/>&emsp;&emsp;(see [Container.get](#Container_get))

<a name="Tier_append" href="Data-Structures#Tier_append">#</a>
Tier.**append**(_obj_)
<br/>&emsp;&emsp;(see [Container.append](#Container_append))

<a name="Tier_insert" href="Data-Structures#Tier_insert">#</a>
Tier.**insert**(_i_, _obj_)
<br/>&emsp;&emsp;(see [Container.insert](#Container_insert))

<a name="Tier_extend" href="Data-Structures#Tier_extend">#</a>
Tier.**extend**(_objs_)
<br/>&emsp;&emsp;(see [Container.extend](#Container_extend))

<a name="Tier_clear" href="Data-Structures#Tier_clear">#</a>
Tier.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#Container_clear))

<a name="Tier_get_attribute" href="Data-Structures#Tier_get_attribute">#</a>
Tier.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


### Item

([AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer))

**Item**(_id=None_, _type=None_, _alignment=None_, _content=None_, _segmentation=None_, _attributes=None_, _text=None_, _tier=None_)

##### Members and Properties

<a name="Item_text" href="Data-Structures#Item_text">#</a>
Item.**text**

The text value of the Item. It can be _None_ (e.g. `<item/>`) or an empty
string (e.g. `<item></item>`). Any non-_None_ value overrides content
selected through a reference attribute (see [Item.value()](#Item_value)).

<a name="Item_id" href="Data-Structures#Item_id">#</a>
Item.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="Item_type" href="Data-Structures#Item_type">#</a>
Item.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#AttributeBearer_type))

<a name="Item_attributes" href="Data-Structures#Item_attributes">#</a>
Item.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

<a name="Item_alignment" href="Data-Structures#Item_alignment">#</a>
Item.**alignment**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**alignment**](#ReferenceAttributeBearer_alignment))

<a name="Item_content" href="Data-Structures#Item_content">#</a>
Item.**content**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**content**](#ReferenceAttributeBearer_content))

<a name="Item_segmentation" href="Data-Structures#Item_segmentation">#</a>
Item.**segmentation**
<br/>&emsp;&emsp;(see [ReferenceAttributeBearer.**segmentation**](#ReferenceAttributeBearer_segmentation))

##### Methods

<a name="Item_value" href="Data-Structures#Item_value">#</a>
Item.**value**(_refattrs=('content', 'segmentation')_)

Return the value of the [Item](#item), which is defined as follows:

1. Return the Item's [text](#Item_text), if specified
2. Otherwise, return the resolved value of the first reference attribute
   _refattr_ (from _refattrs_) that is specified on the Item.

By default, in the absence of [text](#Item_text), this method first tries to
resolve the 'content' reference attribute, and then the 'segmentation'
reference attribute.

Reference attribute resolution is done by [resolve_ref()](#Item_resolve_ref).

<a name="Item_resolve_ref" href="Data-Structures#Item_resolve_ref">#</a>
Item.**resolve_ref**(_refattr_)

Resolve the reference attribute _refattr_ and return the result. This method
uses [ref.resolve()](References#resolve) using the [Tier](#tier) referred by
the same _refattr_ on the Tier of the current Item. It is equivalent to:

```python
ref.resolve(
    item.attributes[refattr],
    item.igt[item.tier.attributes[refattr]]
)
```

<a name="Item_span" href="Data-Structures#Item_span">#</a>
Item.**span**(_start_, _end_)

Return the span of the [Item's](#item) content from _start_ to _end_.
This is computed with [Item.value()](#Item_value) as
`item.value()[start:end]`. If the value is _None_, the span will be _None_,
regardless of the values of _start_ and _end_.

<a name="Item_get_attribute" href="Data-Structures#Item_get_attribute">#</a>
Item.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


### Metadata

([Container](#container),
[AttributeBearer](#attributebearer))

**Metadata**(_id=None_, _type=None_, _attributes=None_, _metas=None_)

##### Members and Properties

<a name="Metadata_metas" href="Data-Structures#Metadata_metas">#</a>
Metadata.**metas**

An accessor to the contained [list](#Container) of [Metas](#meta).

<a name="Metadata_id" href="Data-Structures#Metadata_id">#</a>
Metadata.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="Metadata_type" href="Data-Structures#Metadata_type">#</a>
Metadata.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#AttributeBearer_type))

<a name="Metadata_attributes" href="Data-Structures#Metadata_attributes">#</a>
Metadata.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

##### Methods

<a name="Metadata_get" href="Data-Structures#Metadata_get">#</a>
Metadata.**get**(_obj_id_, _default=None_)
<br/>&emsp;&emsp;(see [Container.get](#Container_get))

<a name="Metadata_append" href="Data-Structures#Metadata_append">#</a>
Metadata.**append**(_obj_)
<br/>&emsp;&emsp;(see [Container.append](#Container_append))

<a name="Metadata_insert" href="Data-Structures#Metadata_insert">#</a>
Metadata.**insert**(_i_, _obj_)
<br/>&emsp;&emsp;(see [Container.insert](#Container_insert))

<a name="Metadata_extend" href="Data-Structures#Metadata_extend">#</a>
Metadata.**extend**(_objs_)
<br/>&emsp;&emsp;(see [Container.extend](#Container_extend))

<a name="Metadata_clear" href="Data-Structures#Metadata_clear">#</a>
Metadata.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#Container_clear))

<a name="Metadata_get_attribute" href="Data-Structures#Metadata_get_attribute">#</a>
Metadata.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


### Meta

([AttributeBearer](#attributebearer))

**Meta**(_id=None_, _type=None_, _attributes=None_, _text=None_, _children=None_)

##### Members and Properties

<a name="Meta_text" href="Data-Structures#Meta_text">#</a>
Meta.**text**

The textual metadata content.

<a name="Meta_children" href="Data-Structures#Meta_children">#</a>
Meta.**children**

Any non-textual meta content. Because Meta objects can contain nested
structures that are not constrained by Xigt, they need to be stored somehow so
they can be produced again when serializing a corpus. If no special parser is
available for these structures, they are left as strings. For instance, in the
following XML snippet, there is a nested `<dc:description>` elements:

```xml
<metadata>
  <meta>
    <dc:description>This corpus has dublin-core metadata</dc:description>
  </meta>
</metadata>
```

<a name="Meta_id" href="Data-Structures#Meta_id">#</a>
Meta.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#AttributeBearer_id))

<a name="Meta_type" href="Data-Structures#Meta_type">#</a>
Meta.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#AttributeBearer_type))

<a name="Meta_attributes" href="Data-Structures#Meta_attributes">#</a>
Meta.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#AttributeBearer_attributes))

##### Methods

<a name="Meta_get_attribute" href="Data-Structures#Meta_get_attribute">#</a>
Meta.**get_attribute**(_key_, _default=None_, _inherit=False_)
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#AttributeBearer_get_attribute))


## Mixins

Below are descriptions for the attributes, properties, or methods common to
multiple data structures given above. The term _DS_ will be used to refer to
the data structure that uses the mixin (e.g. [XigtCorpus](#xigtcorpus),
[Tier](#tier), etc.).

Disclaimer: The use of [mixins](http://en.wikipedia.org/wiki/Mixin) in the
Xigt API is merely an attempt to reduce the redundancy of the code. Other
(perhaps non-Python) codebases can choose other methods for implementing the
common attributes and methods. They are not to be considered types as in a
type hierarchy.

### Container

The [Container](#container) mixin provides two internal data structures, a
**list** and a **dictionary**, although they aren't meant to be directly
accessible. The list holds the objects contained by the _DS_, as in the
[Igt](#igt) contained by a [XigtCorpus](#xigtcorpus). For each object in the
list with an _id_, the dictionary maps the _id_ to the object itself. Note
that it's possible for the list to have more objects than the dictionary in
corpora that allow anonymous (_id_-less) objects. It is an error to have more
than one object in the same [Container](#container) with the same _id_.

Because of the reliance on _id_, every _DS_ using the [Container](#container)
mixin should contain objects using the [AttributeBearer](#attributebearer)
mixin, as the latter provides the [id](#AttributeBearer_id) member. This is
not a problem in practice because (a) the data structures are fixed, and (b)
every data structure uses the [AttributeBearer](#attributebearer) mixin.

##### Behavior

The length of the _DS_ is the length of the list:

```python
>>> len(xc)  # xc is a XigtCorpus containing 5 Igt objects
5
```

Iterating over the _DS_ iterates over its list:

```python
>>> for i, t in enumerate(igt):  # igt is an Igt containing 3 Tiers
...     print(i, t.type)
0 words
1 glosses
2 translations
```

Objects can be retrieved by position in the list or by _id_ (see
[Container.get](#Container_get)). An IndexError is raised for missing list
indices and a KeyError is raised for missing _id_ keys.

```python
>>> tier[0].id  # tier is a Tier with 2 Items with IDs 'w1' and 'w2'
'w1'
>>> tier[3]
[..]
IndexError: list index out of range
>>> tier['w2'].id
'w2'
>>> tier['w3']
[..]
KeyError: 'w3'
```

##### Methods

<a name="Container_get" href="Data-Structures#Container_get">#</a>
Container.**get**(_obj_id_, _default=None_)

Return the object specified by _obj_id_, which may be either a numerical index
in the list, or an [ID](#AttributeBearer_id) in the dictionary. This method
works on both because [IDs](#AttributeBearer_id) may not begin with a number.
If there is neither an object at the _obj_id_ position in the list or with
_obj_id_ as a key in the dictionary, the _default_ value is returned.

<a name="Container_append" href="Data-Structures#Container_append">#</a>
Container.**append**(_obj_)

Insert _obj_ at the end of the list. If _obj_ has an
[ID](#AttributeBearer_id), the dictionary will map the ID to this object.

<a name="Container_insert" href="Data-Structures#Container_insert">#</a>
Container.**insert**(_i_, _obj_)

Insert _obj_ at position _i_ in the list (if _i_ is greater than the length of
the list, it is the same as [append](#Container_append)). Note that this can
change the list indices of other objects in the list. If _obj_ has an
[ID](#AttributeBearer_id), the dictionary will map the ID to this object.

<a name="Container_extend" href="Data-Structures#Container_extend">#</a>
Container.**extend**(_objs_)

[Append](#Container_append) each obj in _objs_ to the _DS_.

<a name="Container_clear" href="Data-Structures#Container_clear">#</a>
Container.**clear**()

Clear both the list and the dictionary so they are empty.


### AttributeBearer

The [AttributeBearer](#attributebearer) mixin adds member variables for
[id](#AttributeBearer_id), [type](#AttributeBearer_type), and general
[attributes](#AttributeBearer_attributes), and defines the behavior for
retrieving them. While [id](#AttributeBearer_id) and
[type](#AttributeBearer_type) are "attributes" in the XML format, they are
considered special in the [data model ](Data-Model), so they are not part of
the [attributes](#AttributeBearer_attributes) dictionary.

##### Members and Properties

<a name="AttributeBearer_id" href="Data-Structures#AttributeBearer_id">#</a>
AttributeBearer.**id**

The identifier for the _DS_. Must be in the form specified by
[Id](Data-Model#id). An id is necessary for the _DS_ to be the target of
reference (and it is good practice to have an id for everything, even if it
isn't the target of reference).

<a name="AttributeBearer_type" href="Data-Structures#AttributeBearer_type">#</a>
AttributeBearer.**type**

The type of the _DS_. Restrictions on types may be placed in a schema.
Generally only [Tiers](#tier) and [Items](#item) have a type specified, but
they can be placed on any data structure. Type specifications are used to
further constrain the _DS_ and its contents, if any. For example, an
[Item](#item) of type `suffix` might only be allowed in a [Tier](#tier) of
type `morphemes` (this would be a constraint on the `morphemes` tier).
Furthermore, type specifications are used to add additional kinds of
information, such as adding new attributes to a [Tier](#tier) or
[Item](#item).

<a name="AttributeBearer_attributes" href="Data-Structures#AttributeBearer_attributes">#</a>
AttributeBearer.**attributes**

The dictionary of attributes for the _DS_ (excluding [id](#AttributeBearer_id)
and [type](#AttributeBearer_type)). This dictionary can be queried and
modified as any Python dictionary, although adding `id` or `type` attributes
will cause problems as they will clash with the [id](#AttributeBearer_id) and
[type](#AttributeBearer_type) properties that already exist. For simple
attribute retrieval, `X.attributes.get(key)` will work, but the provided
[get_attribute()](#AttributeBearer_get_attribute) method allows for attribute
inheritance from containing structures.

##### Methods

<a name="AttributeBearer_get_attribute" href="Data-Structures#AttributeBearer_get_attribute">#</a>
AttributeBearer.**get_attribute**(_key_, _default=None_, _inherit=False_)

Return the value of the attribute given by _key_. If _key_ doesn't exist,
_inherit_ is _True_, and _DS_ is contained by some data structure _P_, return
`P.get_attribute(key, default, inherit)`. Otherwise, return _default_.

### ReferenceAttributeBearer

Reference attributes are attributes used to refer to some other data in the
document. While custom reference attributes can be defined, there are three
that are part of the basic Xigt [data model](#Data-Model):
[alignment](#ReferenceAttributeBearer_alignment),
[content](#ReferenceAttributeBearer_content), and
[segmentation](#ReferenceAttributeBearer_segmentation). These three are given
property accessors for convenience, but they can also be retrieved as
[attributes](#AttributeBearer_attributes). For example, for the
[alignment](#ReferenceAttributeBearer_alignment) reference attribute, these
are equivalent:

<table>
<tr>
  <th>Property access</th><th>Attribute access</th>
</tr>
<tr>
  <td><pre lang="python"><code>obj.alignment</code></pre></td>
  <td><pre lang="python"><code>obj.attributes['alignment']</code></pre></td>
</tr>
<tr>
  <th>Property assignment</th><th>Attribute assignment</th>
</tr>
<tr>
  <td><pre lang="python"><code>obj.alignment = 'a5'</code></pre></td>
  <td><pre lang="python"><code>obj.attributes['alignment'] = 'a5'</code></pre></td>
</tr>
</table>

##### Members and Properties

<a name="ReferenceAttributeBearer_alignment" href="Data-Structures#ReferenceAttributeBearer_alignment">#</a>
ReferenceAttributeBearer.**alignment**

Return or assign the `alignment` attribute.

<a name="ReferenceAttributeBearer_content" href="Data-Structures#ReferenceAttributeBearer_content">#</a>
ReferenceAttributeBearer.**content**

Return or assign the `content` attribute.

<a name="ReferenceAttributeBearer_segmentation" href="Data-Structures#ReferenceAttributeBearer_segmentation">#</a>
ReferenceAttributeBearer.**segmentation**

Return or assign the `segmentation` attribute.


### MetadataBearer

Metadata are the least constrained data structures in Xigt. While the
[Metadata](#metadata) structure must include a list of [Meta](#meta)
structures, each [Meta](#meta) can contain just about anything. This is nice
for allowing alternative forms of metadata (such as
[OLAC](http://www.language-archives.org/OLAC/metadata.html)), but it also
makes it difficult to process in a structured way.

##### Members and Properties

<a name="MetadataBearer_metadata" href="Data-Structures#MetadataBearer_metadata">#</a>
MetadataBearer.**metadata**

A list of [Metadatas](#metadata).