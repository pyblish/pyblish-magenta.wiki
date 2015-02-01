### Magenta

A Maya-oriented validation kit for Pyblish.

**Terminology**

*dev/development*: The side of the project the user works in. Sometimes in pipelines also referred to as the *work* folder.

*asset*: The side of the project published assets reside in. Sometimes in pipelines also referred to as the *published* or *final* folder.

---

**Modeling**

```bash
# Output
[position, UV] per-point
[creasing] per-edge
[user-defined attributes] per-shape
[transform] per-node
```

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

**Rigging**

```bash
# Input
Model

# Output
models
deformation chain
controls
```

- Joints must be hidden.
- Attributes (those not used for controls) should be locked and hidden for animators.
- All animatable controls should contain a consistent suffix.
- All animatable controls must not have any animation applied.
- All rigs should have a Maya characterSet (this should be optional; in some bigger rigs characterSets have made scenes slower by 10x)
- Meshes must have object IDs.
- All rig-nodes that are visible should be non-renderable.
- Rig should have limited number of display layers (or None at all?)

**LookDev**

Look development is the designing of textures and shading for an object. To decouple the 'strict' link between an object's name and the assignment of shader we will use *object IDs* to define what mesh/shape of an asset should get assigned in later stages.

- Shaders may use *shared textures* from a server *resources repository* to reduce memory overhead.
    - It's not recommended to change textures in the server-wide repository as they tend to be re-used through many projects.
- Shaders may use *shared textures* from a project *resources repository* to reduce memory overhead and allow for simple updating of many assets.
- Shaders' specificly designed textures should transfer from dev to asset upon publish (extraction).

**Lighting**

The lighting stage is the scene/shot stage where the render-ready scene gets build and rendered.

**Comp**

This is the compositing stage. Note that this is outside of Maya. (eg. Nuke/Fusion)