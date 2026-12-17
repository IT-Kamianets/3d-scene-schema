# Changesets

Every pull request that changes what the package ships adds a file here (`.changeset/<topic>.md`). Its
text becomes the changelog entry for app developers. See `CONTRIBUTING.md`.

```md
---
'@wawjs/3d-scene-schema': minor
---

Scene schema 1.2.0: `SceneObject` gains an optional `layer` field.
```

`patch` for fixes and documentation, `minor` for an additive schema change. `major` only together with a
new `schema/v{n}/` directory (see `AI.md`). A pull request that only adds the package needs no changeset.
