
 > [[Home]] ▸ [[Introduction]] ▸ **Structural Properties**

Xigt's [alignment expressions](Alignment Expressions) allow for a very
free alignment structure, although most data will not require such
power. It is helpful to consider the possible, or likely, structures of
alignment.

| property      | description |
| ------------- | ---------- |
| single-source | alignments of the same type must come from the same tier |
| precedent     | target tiers occur before derived tiers |
| contiguous    | no item or span intervenes the target of an alignment |
| sequential    | no alignment target precedes those of previous alignments |
| harmonious    | alignments sharing a target share all targets |
| consistent    | harmonious alignments have only one target |
| connected     | all items on a derived tier align to something |
| complete      | all items on a target tier are aligned by items on the derived tier |

All valid Xigt alignments are **single-source**. Certain tasks, such as tabular visualization of IGT instances, work best with, or require, certain properties.

| type | properties | notes |
| ---- | ---------- | ----- |
| type-0 | no constraints | invalid in Xigt data |
| xigt-permissive | single-source | minimum requirements for Xigt (assumed for all following) |
| interlinear-a | precedent, contiguous, sequential, consistent | allows context-free tabular display |
| interlinear-b | contiguous, sequential, harmonious | allows tabular display with computed columns |
