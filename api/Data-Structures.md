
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

XigtCorpus.**igts**

XigtCorpus.**get** (see [Container.get](#container))

XigtCorpus.**append** (see [Container.append](#container))

XigtCorpus.**insert** (see [Container.insert](#container))

XigtCorpus.**extend** (see [Container.extend](#container))

XigtCorpus.**clear** (see [Container.clear](#container))

XigtCorpus.****

XigtCorpus.****

#### Igt

([Container](#container),
[AttributeBearer](#attributebearer),
[MetadataBearer](#metadatabearer))

#### Tier

([Container](#container),
[AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer),
[MetadataBearer](#metadatabearer))

#### Item

([AttributeBearer](#attributebearer),
[ReferenceAttributeBearer](#referenceattributebearer))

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