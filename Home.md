### Magenta

A Maya-oriented validation kit for Pyblish.

**Modeling**

- Models must not have construction history
- Models must be in a single top group
- Models must not have any empty null groups
- Models must have a single uv-set (the default *map1*)
- Models must not have non-manifold geometry
- Models must not have lamina faces (faces sharing all edges)
- Models must be extracted without any shaders
- Models must not have any intermediate shapes
  - Though sometimes we want to directly extract shading into the dev workspace of lookDev.
- Models *may* be checked on non-unique names
- Models *may* be checked whether they contain the exact same geometry twice
- Models *may* be checked on non-renamed geo (eg. warn if user has pCube1, pCube2 remaining)

**Layout**
The Layout is the set building process which is created with only references of published assets.
*Note: A layout can also result in a propSet which is a collection of props that is then again used in another layout/set.*
*Note: Terminology here is often confusing, think of layout as creating a: set, collection, group of things or the entirely filled shot environment.*

- Layout *must* only contain referenced nodes (upon extraction)
- Layout *may* contain deformed referenced nodes (note that the result here is new output shapes which are non-referenced)