# Notice

This project is a Rust port of the "Create your own adventure" (CYOA) feature
built into [calibre](https://calibre-ebook.com/), originally implemented in
Python by Kovid Goyal:

- `src/calibre/ai/cyoa.py` — © 2026, Kovid Goyal <kovid at kovidgoyal.net>, GPLv3
- `src/calibre/ai/structured.py` — same license/author
- `src/calibre/gui2/cyoa/epub.py` — same license/author

The core prompt text, JSON schema field descriptions, style tables and story-state
merge algorithm derive from those files, in places verbatim. The loaded prompts
also include project adaptations for active cast limits and zero NPCs, schema field
order, chapter retitling and an opening identity review. Original captures remain
under `reference/`; loaded defaults live under
`cyoa-infrastructure/src/generation/defaults/`. Backend compatibility instructions
are isolated in each backend adapter.
That makes this project a derivative work, so it is licensed **GPL-3.0**, the
same as calibre — see `LICENSE`.

Upstream project: https://github.com/kovidgoyal/calibre

`reference/calibre/` contains temporary copies of the three files above, kept
only as a porting aid. They should be deleted once the port is complete; their
removal does not change the licensing position above.

## option-ext 0.2.0

The dependency chain `directories → dirs-sys → option-ext` includes
`option-ext`, authored by Simon Ochsenreither and licensed under the
Mozilla Public License 2.0. We use the published crate without modification.

- License text: [MPL-2.0](licenses/MPL-2.0.txt).
- Exact-version source: [option-ext 0.2.0 on crates.io](https://crates.io/crates/option-ext/0.2.0).
- Source archive: <https://crates.io/api/v1/crates/option-ext/0.2.0/download>.
- Upstream: <https://github.com/soc/option-ext>.

Recipients can obtain the MPL-covered source from the exact-version archive above.
When distributing a binary containing this dependency, include this notice and the
license text with that distribution and keep access to the corresponding source
available. This notice preserves the dependency's terms; it does not change the
application's GPL-3.0-only license. Other dependency notices remain a separate
release-packaging obligation.
