# Changelog

## 0.17.1

- Fixed: the release caller (`.github/workflows/release.yml`) grants the permissions the central release asks for (`id-token`, `attestations`, `packages` besides `actions: read` and `contents: write`); the run of the tag v0.17.0 was refused at startup, so 0.17.0 was never released. The code is the one of 0.17.0.

## 0.17.0

The crates `fs-components-words` and `fs-components-mf2` (components 0.16.0) continue here as `fs-kernel-words` and `fs-kernel-mf2`, code unchanged. Breaking: new crate name and path; the old name gets no further release.
