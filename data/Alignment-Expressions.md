 > [[Home]] ▸ [[Introduction]] ▸ **Alignment Expressions**

Alignment expressions, such as [alignment](Data-Model#alignment),
[content](Data-Model#content), or [segmentation](Data-Model#segmentation),
are used for both simple and complex referencing of data and annotations
in Xigt.

# Grammar

Alignment expressions are defined using the following grammar:

    <AlgnExpr>  := <Selection> | <Selection> <Delim> <AlgnExpr>
    <Selection> := <identifier> <Range>
    <Delim>     := `,' | `+'
    <Range>     := `[' <Spans> `]' | ε
    <Spans>     := <Span> | <Span> <Delim> <Spans>
    <Span>      := <integer> `:' <integer>

That is, an alignment expression contains one or more selections joined
with delimiters (or "operators") `,` or `+`. A selection selects the
content of an [item](Data Model#item), using an item
[id](#Data Model#idattribute) with an optional range. If the range is
not specified, it selects the entire contents of that item. The range,
if specified, contains one or more spans joined with the same delimiters
`,` or `+`. Each span is expressed as two indices joined with a colon,
where the indices are 0-based, and the second index is the position to
stop at (exclusively). This behavior is the same as the slice notation
of programming languages like [Perl](http://perl.org) or
[Python](http://python.org), where the difference of the two indices is
the length of the span. The [examples](#examples) at the end of this
section may help make this clear.

# Theoretical Concerns

An alignment expression encodes a relationship between an item and one
or more target items (or sub-parts thereof). Therefore, if we consider
the discretized contents of items to be nodes in a graph, an alignment
expression is a [directed hyperedge](http://en.wikipedia.org/wiki/Hypergraph)
linking the set of nodes of the source item to a set of nodes from the
target items.

However, I don't necessarily find thinking of alignment expressions in
this way useful. For instance, if we allow ranges to express time spans,
such as in audio data, then the contents cannot readily be discretized
in order to represent nodes in the graph.

# Simplifying Alignment Expressions

Alignment expressions can be transformed so that complex ranges can be
made into simple (i.e. single) spans. This may be easier for
computational processors to deal with.

An alignment expression of `x1[0:1+2:3]` is equivalent to
`x1[0:1]+x1[2:3]`. That is, when one encounters an operator within a
range, one can "flatten" the selection by terminating the first span,
appending the operator, repeating the previously seen
[Ref](Data Model#ref) and opening a new span. This works as long as the
operators have the same interpretation when joinng spans and when
joining selections.

# Resolving Alignment Expressions

Determining the content that an alignment expression refers to is called
"resolving" the alignment expression. These resolutions are most
frequently necessary for determining selected item content from the
[content](Data Model#content) or [segmentation](Data Model#segmentation)
reference attributes.

Alignment expressions, by default, have two operators: `,` and `+`. The
`,` operator means to join the two selections or spans with some
delimiter (by default a space character), where the `+` operator means
to join the selections or spans directly.

A selection without a character range resolves to the entire content of
the selected item. If a range is specified, it is the content of the
item within the range.

One algorithm for resolving alignment expressions may iterate over
selections (perhaps found using regular expressions). For each
selection, first retrieve the content of the referred item, then iterate
over the spans in the range (perhaps using a second regular expression).
Extract the contents of each span and join them with the operator
specified. When a selection is resolved, resolve the next selection, and
join them with the operator between them.

To get an accurate resolution, it is important to resolve each selection
and each span in order. If this is not important (e.g. you may simply
want know the range for a particular item), it may be useful to first
[simplify](#simplifyingalignmentexpressions) the alignment expression,
then collect all selections which use the item id you are interested in.

# Examples

Given the following items:

```xml
<item id="a1">one</item>
<item id="a2">two</item>
```


The following alignment expressions will select the following strings:

```python
a1                  -> "one"
a1,a2               -> "one two"
a1+a2               -> "onetwo"
a1[0:1]             -> "o"
a1[0:1,2:3]         -> "oe"
a1[1:3]+a2[1:2+0:1] -> "newt"
```