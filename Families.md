Every possible type or category of asset that can be persisted on disk as one or more files.

**Table of contents**

- [Model](#model)
- [Rig](#rig)
- [Shader](#shader)

##### Model

```bash
# output
node type(s): [transform, mesh, nurbsSurface, nurbsCurve]
```
- MUST NOT have construction history
- MUST be in a single top group
- MUST NOT have any empty null groups
- MUST have a single uv-set (the default *map1*)
- MUST NOT have non-manifold geometry
- MUST NOT have lamina faces (faces sharing all edges)
- MUST have correct Shape names (which is "{meshTransform}Shape")
- MUST NOT have empty namespaces
- MUST NOT have any namespaces
- MUST have normal render stats (the double sided, opposite, reflection, refraction attributes)
- MUST have the correct mesh/geometry naming pattern applied. (eg. _GEO suffix)
- MUST be extracted without any shaders
- MUST NOT have any intermediate shapes
- MAY have non-unique names
- MAY contain the exact same geometry twice (?)
- MAY contain nodes with default names

##### Rig

```bash
# input
model(s)

# output
node type(s): [any]
```

- MUST not have joints visible.
- MUST have private attributes locked and hidden.
- SHOULD contain controls with consistent suffix.
- MUST NOT contain animated controls.
- MAY contain a Maya characterSet
- MUST NOT contain unconnected/unused intermediate shapes
- MUST use differing naming pattern for blendShapes/proxy than for normal render geometry.
- MUST NOT contain meshes without an object ID.
- MUST NOT contain renderable utility-nodes.
- MAY contain a limited number of display layers

#### Shader

```bash
# input
model(s)

# output
node type(s): [shadingDependNode]
```
- MAY use textures from a server resources repository.
- MAY use textures from a project resources repository.
