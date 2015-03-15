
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

#### XigtCorpus

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**XigtCorpus**(_id_, _attributes_, _metadata_, _igts_, _mode_)

##### Members and Properties

XigtCorpus.**igts**

XigtCorpus.**id**
(see [AttributeBearer.**id**](#attributebearer))

XigtCorpus.**attributes**
(see [AttributeBearer.**attributes**](#attributebearer))

##### Methods

XigtCorpus.**get**
(see [Container.get](#container))

XigtCorpus.**append**
(see [Container.append](#container))

XigtCorpus.**insert**
(see [Container.insert](#container))

XigtCorpus.**extend**
(see [Container.extend](#container))

XigtCorpus.**clear**
(see [Container.clear](#container))

XigtCorpus.**get_attribute**
(see [AttributeBearer.**get_attribute**](#attributebearer))

XigtCorpus.****

#### Igt

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

**Igt**(_id_, _type_, _attributes_, _metadata_, _tiers_, _corpus_)

##### Members and Properties

Igt.**tiers**

Igt.**id**
(see [AttributeBearer.**id**](#attributebearer))

Igt.**attributes**
(see [AttributeBearer.**attributes**](#attributebearer))

##### Methods

Igt.**get**
(see [Container.get](#container))

Igt.**append**
(see [Container.append](#container))

Igt.**insert**
(see [Container.insert](#container))

Igt.**extend**
(see [Container.extend](#container))

Igt.**clear**
(see [Container.clear](#container))

Igt.**get_attribute**
(see [AttributeBearer.**get_attribute**](#attributebearer))

#### Tier

([Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer),
[MetadataBearer](#metadatabearer))

**Tier**(_id_, _type_, _alignment_, _segmentation_, _content_, _attributes_, _metadata_, _items_, _igt_)

##### Members and Properties

Tier.**items**

Tier.**id**
(see [AttributeBearer.**id**](#attributebearer))

Tier.**attributes**
(see [AttributeBearer.**attributes**](#attributebearer))

##### Methods

Tier.**get**
(see [Container.get](#container))

Tier.**append**
(see [Container.append](#container))

Tier.**insert**
(see [Container.insert](#container))

Tier.**extend**
(see [Container.extend](#container))

Tier.**clear**
(see [Container.clear](#container))

Tier.**get_attribute**
(see [AttributeBearer.**get_attribute**](#attributebearer))

#### Item

([AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer))

**Item**(_id_, _type_, _alignment_, _segmentation_, _content_, _attributes_, _text_, _tier_)

##### Members and Properties

Item.**items**

Item.**id**
(see [AttributeBearer.**id**](#attributebearer))

Item.**attributes**
(see [AttributeBearer.**attributes**](#attributebearer))

##### Methods

Item.**get_attribute**
(see [AttributeBearer.**get_attribute**](#attributebearer))

#### Metadata

([Container](#container),
[AttributeBearer](#attributebearer))

#### Meta

([AttributeBearer](#attributebearer))

## Supertypes

#### Container

#### AttributeBearer

#### ReferenceAttributeBearer

#### MetadataBearer