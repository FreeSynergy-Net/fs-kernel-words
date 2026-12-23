# fs-kernel-words

Two crates. `fs-kernel-words`: translatable text of FreeSynergy as a kernel crate: the `Words` trait, text objects (`Readable`, `Message`, the shared set), `Catalog`, the date-names interface. Depends only on `fs-kernel-types`, serde and serde_json.

History: this crate was `fs-components-words` in `fs-kernel-components` (`crates/fs-components-words`, last state 0.16.0 at 99c03ca0); the history is kept. Developed with AI participation (Claude Code), named openly.

`fs-kernel-mf2` (was `fs-components-mf2`, 1401 lines): the texts as Unicode MessageFormat 2 over the `mf2` library, fallback chain, pairing check, loader of packed catalogs; it keeps its ICU pins (=2.4.0).
