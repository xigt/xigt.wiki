
 > [[Home]] ▸ [API Reference](Home#api-reference) ▸ **Queries**

The [xigt.ref](References) module (see [[References]]) describes the basic
mechanics of resolving references in Xigt data, but often a more complex query
is needed. For instance, it may be useful to know what 
[word](Basic-Schema#words) a [gloss](Basic-Schema#glosses) came from, and the
[morphemes](Basic-Schema#morphemes) (which align to words and which the
glosses align to) are unimportant. Similarly, it may be useful to know what
set of glosses align to a particular word. The **xigt.query** module provides
functions for executing these queries.

<a name="ancestors" href="Queries#ancestors">#</a>
query.**ancestors**(_obj_, _refattrs=('alignment', 'segmentation')_)



<a name="descendants" href="Queries#descendants">#</a>
query.**descendants**(_obj_, _refattrs=('alignment', 'segmentation')_)


<a name="ascend" href="Queries#ascend">#</a>
query.**ascend**(_obj_, _refattrs_)

<a name="descend" href="Queries#descend">#</a>
query.**descend**(_obj_, _refattrs_)

<a name="_" href="Queries#_">#</a>
query.**_**()

<a name="_" href="Queries#_">#</a>
query.**_**()

<a name="_" href="Queries#_">#</a>
query.**_**()
