### Example Directory Layout 

The directory layout we recommend is an asset-oriented one where the asset itself is the the top level containing all its own data within it. Within each asset we separate into different stages of the pipeline referred to as **Tasks**, for example: Modeling, Animation, LookDev, Rigging, Lighting, Compositing, etc.

By default we differentiate between two types of entities within a project: **Assets** and **Shots**. To clarify this distinction within the directory layout we separate these two entities into their own folders:

```
- {project}/assets/
- {project}/shots/
```

Here are some example for **Assets**:

```
- {project}/assets/ben/modeling/work
- {project}/assets/ben/modeling/publish
- {project}/assets/ben/rigging/work
- {project}/assets/ben/rigging/publish
- {project}/assets/ben/lookdev/work
- {project}/assets/ben/lookdev/publish
```

Here are some example for **Shots**:
```
- {project}/assets/s01e01/sh1000/animation/work
- {project}/assets/s01e01/sh1000/animation/publish
- {project}/assets/s01e01/sh1000/lighting/work
- {project}/assets/s01e01/sh1000/lighting/publish
- {project}/assets/s01e01/sh1000/comp/work
- {project}/assets/s01e01/sh1000/comp/publish
```
