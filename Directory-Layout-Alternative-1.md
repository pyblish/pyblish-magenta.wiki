### Goal

To provide for a object-oriented directory layout, with the following features.

- Little or no duplication of *information*
- Programmability
- Searchability
- Logistical (archiving, outsourcing)
- Logical (think object-orientation)

To ultimately open up doors to techniques previously impossible; such as sidecar files for metadata.

### Implementation

An asset may be arbitrarily sub-divided, such as `asset`/`sub-asset` e.g. `Hero`/`rig`

```bash
/Hero/rig/private/marcus/maya/scenes/my_save.mb
```

Published files are contained within the asset.

```bash
/Hero/rig/public/v001.ext
```

The same is true for shots, or any arbitrary content.

```bash
/shot01/animation/public/Asset1/pointcache/v001.ext
/shot02/animation/private/marcus/maya
```

### Metadata

When assets are fully encapsulated, individual divisions may host additional metadata.

```bash
# /shot01
- name
- description
- length

# /Hero/rig
- name
- description
- outputs
- inputs

# /shot01/animation/public/Asset1/pointcache
- author
- date
- startFrame
- endFrame
```