# Checklist: fs-kernel-words

- [ ] Wave (one): release 0.17.0 first, then components 0.17.0 (22 crates) and fs-kernel-forms 0.22.0, fs-kernel-starter (3 manifests), the modules catalog, event, files, group, packages, person, planning, text at their next pin round, then fs-kernel-settings on the registry version. No shim, no re-export; `fs-components-words` gets no further release.
- [ ] `fs-components-mf2` gets no further release; its readers (17 components crates, 51 forms files) switch in the same wave as the words readers.
- [ ] The legacy code programs (fs-activities, fs-broadcast, fs-messages, fs-resources, fs-texts) are not switched.
- [ ] `fs-tool-release/data/security-list.toml`: move any entry of `fs-components-words` to this repo name in the same wave.
- [ ] Wave row lists an empty `cargo tree -i fs-components-words` per switched repo.
- [ ] First landing: manifest and CI callers still to add (first-landing step of the tool).
