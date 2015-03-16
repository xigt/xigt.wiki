
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **Data Structures**

The six data structures in the Xigt [[Data Model]] are eponymously
represented in the API: [XigtCorpus](#xigtcorpus), [Igt](#igt),
[Tier](#tier), [Item](#item), [Metadata](#metadata), and [Meta](#meta).
However, often several structures share similar properties or methods,
so for convenience their details are described once in the list of
supertypes: [Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer), and
[MetadataBearer](#metadatabearer).

## Data Structures


### XigtCorpus

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**XigtCorpus**([_id=None_, _attributes=None_, _metadata=None_, _igts=None_, _mode=None_])

##### Members and Properties

XigtCorpus.**igts**

<a href="Data-Structures#XigtCorpus_id">#</a>
XigtCorpus.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#XigtCorpus_attributes">#</a>
XigtCorpus.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#XigtCorpus_get">#</a>
XigtCorpus.**get**(obj_id[, _default=None_])
<br/>&emsp;&emsp;(see [Container.get](#container_get))

<a href="Data-Structures#XigtCorpus_append">#</a>
XigtCorpus.**append**(obj)
<br/>&emsp;&emsp;(see [Container.append](#container_append))

<a href="Data-Structures#XigtCorpus_insert">#</a>
XigtCorpus.**insert**(i, obj)
<br/>&emsp;&emsp;(see [Container.insert](#container_insert))

<a href="Data-Structures#XigtCorpus_extend">#</a>
XigtCorpus.**extend**(objs)
<br/>&emsp;&emsp;(see [Container.extend](#container_extend))

<a href="Data-Structures#XigtCorpus_clear">#</a>
XigtCorpus.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#container_clear))

<a href="Data-Structures#XigtCorpus_get_attribute">#</a>
XigtCorpus.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


### Igt

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**Igt**([_id=None_, _type=None_, _attributes=None_, _metadata=None_, _tiers=None_, _corpus=None_])

##### Members and Properties

Igt.**tiers**

<a href="Data-Structures#Igt_id">#</a>
Igt.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#Igt_attributes">#</a>
Igt.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#Igt_get">#</a>
Igt.**get**(obj_id[, _default=None_])
<br/>&emsp;&emsp;(see [Container.get](#container_get))

<a href="Data-Structures#Igt_append">#</a>
Igt.**append**(obj)
<br/>&emsp;&emsp;(see [Container.append](#container_append))

<a href="Data-Structures#Igt_insert">#</a>
Igt.**insert**(i, obj)
<br/>&emsp;&emsp;(see [Container.insert](#container_insert))

<a href="Data-Structures#Igt_extend">#</a>
Igt.**extend**(objs)
<br/>&emsp;&emsp;(see [Container.extend](#container_extend))

<a href="Data-Structures#Igt_clear">#</a>
Igt.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#container_clear))

<a href="Data-Structures#Igt_get_attribute">#</a>
Igt.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


### Tier

([Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer),
[MetadataBearer](#metadatabearer))

**Tier**([_id=None_, _type=None_, _alignment=None_, _segmentation=None_, _content=None_, _attributes=None_, _metadata=None_, _items=None_, _igt=None_])

##### Members and Properties

Tier.**items**

<a href="Data-Structures#Tier_id">#</a>
Tier.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#Tier_type">#</a>
Tier.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#attributebearer_type))

<a href="Data-Structures#Tier_attributes">#</a>
Tier.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#Tier_get">#</a>
Tier.**get**(obj_id[, _default=None_])
<br/>&emsp;&emsp;(see [Container.get](#container_get))

<a href="Data-Structures#Tier_append">#</a>
Tier.**append**(obj)
<br/>&emsp;&emsp;(see [Container.append](#container_append))

<a href="Data-Structures#Tier_insert">#</a>
Tier.**insert**(i, obj)
<br/>&emsp;&emsp;(see [Container.insert](#container_insert))

<a href="Data-Structures#Tier_extend">#</a>
Tier.**extend**(objs)
<br/>&emsp;&emsp;(see [Container.extend](#container_extend))

<a href="Data-Structures#Tier_clear">#</a>
Tier.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#container_clear))

<a href="Data-Structures#Tier_get_attribute">#</a>
Tier.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


### Item

([AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer))

**Item**([_id=None_, _type=None_, _alignment=None_, _segmentation=None_, _content=None_, _attributes=None_, _text=None_, _tier=None_])

##### Members and Properties

Item.**items**

<a href="Data-Structures#Item_id">#</a>
Item.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#Item_type">#</a>
Item.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#attributebearer_type))

<a href="Data-Structures#Item_attributes">#</a>
Item.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#Item_get_attribute">#</a>
Item.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


### Metadata

([Container](#container),
[AttributeBearer](#attributebearer))

**Metadata**([_id=None_, _type=None_, _attributes=None_, _metas=None_])

##### Members and Properties

Metadata.**metas**

<a href="Data-Structures#Metadata_id">#</a>
Metadata.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#Metadata_type">#</a>
Metadata.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#attributebearer_type))

<a href="Data-Structures#Metadata_attributes">#</a>
Metadata.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#Metadata_get">#</a>
Metadata.**get**(obj_id[, _default=None_])
<br/>&emsp;&emsp;(see [Container.get](#container_get))

<a href="Data-Structures#Metadata_append">#</a>
Metadata.**append**(obj)
<br/>&emsp;&emsp;(see [Container.append](#container_append))

<a href="Data-Structures#Metadata_insert">#</a>
Metadata.**insert**(i, obj)
<br/>&emsp;&emsp;(see [Container.insert](#container_insert))

<a href="Data-Structures#Metadata_extend">#</a>
Metadata.**extend**(objs)
<br/>&emsp;&emsp;(see [Container.extend](#container_extend))

<a href="Data-Structures#Metadata_clear">#</a>
Metadata.**clear**()
<br/>&emsp;&emsp;(see [Container.clear](#container_clear))

<a href="Data-Structures#Metadata_get_attribute">#</a>
Metadata.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


### Meta

([AttributeBearer](#attributebearer))

**Meta**([_id=None_, _type=None_, _attributes=None_, _text=None_])

##### Members and Properties

Meta.**text**

<a href="Data-Structures#Meta_id">#</a>
Meta.**id**
<br/>&emsp;&emsp;(see [AttributeBearer.**id**](#attributebearer_id))

<a href="Data-Structures#Meta_type">#</a>
Meta.**type**
<br/>&emsp;&emsp;(see [AttributeBearer.**type**](#attributebearer_type))

<a href="Data-Structures#Meta_attributes">#</a>
Meta.**attributes**
<br/>&emsp;&emsp;(see [AttributeBearer.**attributes**](#attributebearer_attributes))

##### Methods

<a href="Data-Structures#Meta_get_attribute">#</a>
Meta.**get_attribute**(key[, _default=None_, _inherit=False_])
<br/>&emsp;&emsp;(see [AttributeBearer.**get_attribute**](#attributebearer_get_attribute))


## Supertypes


### Container

<a href="Data-Structures#Container_get">#</a>
Container.**get**(obj_id[, _default=None_])

<a href="Data-Structures#Container_append">#</a>
Container.**append**(obj)

<a href="Data-Structures#Container_insert">#</a>
Container.**insert**(i, obj)

<a href="Data-Structures#Container_extend">#</a>
Container.**extend**(objs)

<a href="Data-Structures#Container_clear">#</a>
Container.**clear**()


### AttributeBearer

<a href="Data-Structures#AttributeBearer_id">#</a>
AttributeBearer.**id**

<a href="Data-Structures#AttributeBearer_type">#</a>
AttributeBearer.**type**

<a href="Data-Structures#AttributeBearer_attributes">#</a>
AttributeBearer.**attributes**

<a href="Data-Structures#AttributeBearer_get_attribute">#</a>
AttributeBearer.**get_attribute**(key[, _default=None_, _inherit=False_])


### ReferenceAttributeBearer

<a href="Data-Structures#ReferenceAttributeBearer_alignment">#</a>
ReferenceAttributeBearer.**alignment**

<a href="Data-Structures#ReferenceAttributeBearer_content">#</a>
ReferenceAttributeBearer.**content**

<a href="Data-Structures#ReferenceAttributeBearer_segmentation">#</a>
ReferenceAttributeBearer.**segmentation**


### MetadataBearer

<a href="Data-Structures#MetadataBearer_metadata">#</a>
MetadataBearer.**metadata**
