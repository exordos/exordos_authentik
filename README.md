<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos Authentik

Exordos element wrapper for Authentik.

- Element name: `authentik`
- Element version: `2026.8.7`
- Upstream archive: https://github.com/goauthentik/authentik/archive/refs/tags/version/2026.8.7.tar.gz

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The repository contains the Exordos wrapping;
the build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the element version from Git. For a release, tag
the intended commit with the corresponding element version and push the tag.

## Stand verification

The Authentik 2026.8.7 build on the test stand passed the readiness check
and the standard sign-in flow. The session returned the signed-in identity
from `/api/v3/core/users/me/`.

## GitHub Actions

`.github/workflows/exordos-element.yml` uses the shared Exordos CI workflow.
It runs on pushes to branches other than `master`, on tags, and by manual
dispatch. Tag builds are marked as `latest`. Configure the repository secret
`PUSH_CFG` for publishing.
