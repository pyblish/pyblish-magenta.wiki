![image](https://cloud.githubusercontent.com/assets/2152766/5992875/7932b58a-aa33-11e4-87ef-a1f899b1c441.png)

### Magenta

A Maya-oriented validation kit for Pyblish.

### Families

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
