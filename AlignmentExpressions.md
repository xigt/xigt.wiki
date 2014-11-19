# Alignment Expressions

## Alignment, Content, and Segmentation

There are three primary alignment expression attributes available to all items (unless disallowed by a schema extension):

##### alignment
 
Structural alignments; when item `y1` specifies `alignment="x1"`,
that means that `y1` annotates `x1`.

##### content

Specifies where the content of the annotation (e.g. the word or label)
comes from. If the item doesn't give a value explicitly, the resolution
of `content` becomes the value.

##### segmentation

Many kinds of tiers (e.g. `words`, `morphemes`) simply break up
items of the tier they annotate into smaller items, and the
`segmentation` alignment expression is good for that task. In
effect, it is the same as making an `alignment` and `content`
point to the same spans (i.e. it both annotates and gets its
value from the spans). The `segmentation` attribute cannot
co-occur with `alignment` or `content`.
                  