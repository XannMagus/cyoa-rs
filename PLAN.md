# CYOA architecture and development plan

## Authority of project decisions

Domain vocabulary is collected in [GLOSSARY.md](GLOSSARY.md). The
[ADR index](docs/adr/README.md) adapts established decision rationale into focused
records linked to the existing contracts; it adds no new behavioral decisions.

Read this plan in full, then [the project contracts](docs/decisions/README.md).
Explicit user decisions and those contracts override Calibre code, source notes,
and historical sketches below. "Faithful port" always means faithful except for
recorded deviations. Do not restore a Python behavior that contradicts a contract,
or weaken a regression to make such a change pass. The required-test registry and
`bash scripts/check_contracts.sh` guard existing coverage in CI and local work.
The contract catalog distinguishes implemented guarantees from pending obligations.

**Current status:** the Linux REPL is the lean MVP. The reusable application
library owns canonical session and persistence policy; the
[ownership audit](reviews/2026-11-03-iso-functional-cleanup/README.md) records the
completed behavior-preserving cleanup. Expanded roleplay, TUI/GUI and export are
future work.

The [roadmap](docs/plans/mvp-and-roadmap.md) preserves future roleplay, presentation
and export requirements. The next feature slice has not been selected. The
[technical proposal](docs/plans/2026-11-02-technical-contract.md) is design material,
not an approved work order. Current behavior and pending obligations live in
[the contracts](docs/decisions/README.md); dated verification belongs in backend
references and the linked review evidence.

## Documentation maintenance

Follow the [documentation policy](AGENTS.md#documentation-maintenance): update
current guidance in place and use Git for previous versions.

## Context

Calibre ships a built-in AI game, "Create your own adventure" (CYOA): an LLM-driven
choose-your-own-adventure engine with world generation, a generated cast, and an
open-ended turn loop. The original Qt-free engine is
`src/calibre/ai/cyoa.py`, with a Qt GUI under `src/calibre/gui2/cyoa/`. Local source
reference copies are under `reference/calibre/`; no external checkout is required.

The user wants this specific functionality but:

- does not use calibre and does not want Python;
- does not want to pay per-token for a metered API, and does not want to run a local
  LLM. They hold subscriptions to more than one CLI coding agent (Claude Code, OpenAI
  Codex CLI) across different machines, and want generation to ride whichever
  subscription is available on the machine they're working from, not a specific
  vendor.

Calibre's CYOA reaches every provider through one pluggable interface
(`AIProvider.generate_structured_output`, `cyoa.py:64-70`) with only three call sites,
so the engine is cleanly separable from the backend. The plan is therefore a faithful
port of the engine logic and prompts into Rust, with **two co-equal backends** that
each shell out to a CLI coding agent's headless/non-interactive mode as a subprocess:
`claude -p` (Claude Code) and `codex exec` (OpenAI Codex CLI). Because the engine owns
all state and the model owns none, a stateless one-shot subprocess per call is an
exact match for the original design rather than a compromise, and it holds equally
for both backends.

**Neither backend is the "real" one with the other as a fallback.** This project will
likely be implemented across sessions using different coding agents on different
machines (a Claude Code session on one machine, a Codex session at home) — each of
which comes with live, already-authenticated access to its *own* CLI (`claude` or
`codex` respectively) but not necessarily the other. See "Backend parity and
cross-agent handoff" below for how that shapes the work.

The implemented product is a standalone Rust REPL with save/resume. TUI and
Markdown/EPUB export remain future capabilities.

## Current scope

The playable REPL and reusable application library are implemented. Both CLI
inference backends are co-equal; persistence is local and images are disabled.
Future capabilities are tracked in the roadmap rather than assigned an automatic
next phase.

## Game behavior and porting rationale

[Engine notes](reference/00-engine-notes.md) explain the original memory model,
delta merge and chapter/prose behavior. [Project contracts](docs/decisions/README.md)
define the Rust port's deliberate differences and current regression obligations;
the [ADRs](docs/adr/README.md) explain those decisions. Source parity never overrides
those contracts.

## Backend parity and cross-agent handoff

Claude Code (`claude -p`) and Codex CLI (`codex exec`) are co-equal inference
backends. Both adapters and their independent live headless gates are implemented.
Neither is primary and no silent vendor or metered-auth fallback is permitted.

For backend changes, verify the matching authenticated CLI with real calls. Use
published documentation for anything that cannot be exercised and explicitly mark
it unverified. Existing evidence does not verify later CLI versions or new request
shapes. Keep observations in [Claude](reference/01-claude-cli.md) or
[Codex](reference/02-codex-cli.md), with confirmed findings separate from open
questions; never claim an unrun backend is confirmed. These references own exact
invocations and compatibility limits.

Backend-specific schema, prompt or protocol tolerance belongs in that backend's
adapter alone (ARCH-003). Keep shared wire DTOs, schema generation and prompt
rendering vendor-neutral. Vendor-neutral process supervision may be shared without
interpreting either protocol.

## Project layout

### Clean Architecture, DDD, and lightweight CQRS

Adopt the following logical layers. Preserve calibre's game behavior while using
DDD to express meaningful domain concepts and invariants, without introducing
repositories, factories, or aggregates merely by convention.

| Layer | Responsibility |
|---|---|
| Domain | Vendor-agnostic business logic: worlds, characters, turns, summaries, merge rules, validation, chapters, rewind, and game invariants. No terminal, CLI protocol, filesystem, or vendor concerns. |
| Application / use cases | Orchestrates world generation, starting a game, taking a turn, saving, and exporting through domain operations and inward-owned ports such as `StoryGenerator` and `GameRepository`. |
| Presentation | Driving interfaces: Clap commands, headless input/output, TUI screens, and any future HTTP API. Translates external input into application commands and query results into views. |
| Infrastructure | Driven adapters: Claude/Codex subprocesses, filesystem persistence, configuration loading, and export encoders. Implements ports required by the application/domain. |

Dependency direction is inward:

```text
Presentation   --> Application --> Domain
Infrastructure --> application/domain ports
main.rs wires concrete implementations into the application
```

The application may hold and invoke infrastructure implementations through traits
owned by the application (or domain where intrinsically appropriate). It must not
import concrete presentation or infrastructure types. Presentation-specific
callbacks and framework types do not cross this boundary; progress is exposed
through inward-owned contracts. The executable is the composition root and may
depend on all layers to wire them together.

Use lightweight CQRS: commands express intent and may change state (turns and
rewind); queries return read-only views (borrowed session
views). Commands may return their outcome and errors. This does not
require separate databases, a message bus, or event sourcing. Keep the existing
turn log and derived state model. Failed generation must not commit partial state.

Application generation ports should speak in meaningful world/cast/turn types.
Raw JSON, CLI event envelopes, and vendor usage formats belong behind adapters;
normalize and validate external output before it can change domain state. The
low-level JSON backend interface is internal to infrastructure, separate from the
domain-facing generation capability.

Separate vendor and save DTOs from domain types when their constraints differ.
Tolerant wire deserialization must not weaken domain invariants. Do not duplicate
types when there is no meaningful distinction. Preserve the existing external
defaults, normalization rules, and migration behavior through explicit mapping.

The five workspace crates enforce these dependencies. The workspace implements
domain rules, generation/persistence use cases, both backends and Linux headless play.

### Current workspace layout

```text
cyoa-core/            domain types, business ports, summary merge, chapters, limits and rewind
cyoa-application/     canonical session, generation/persistence policy and execution ports
cyoa-infrastructure/ CLI backends, templates, save codec, runners and supervised atomic storage
cyoa-presentation/   CLI/REPL interaction and Linux headless input/output
cyoa-cli/            executable composition root
```

`scripts/check_architecture.sh` (Bash + `jq`) checks workspace dependency direction in CI,
including dev/build dependencies. Domain and application external crates are an
explicit allowlist (today `indexmap`/`thiserror` and `thiserror`), so any new one is
a deliberate decision. It also rejects vendor names in code (not comments) of the
shared generation modules (ARCH-003). Infrastructure and presentation may depend on application
and domain, but not on each other. Only the composition root imports both. The low-level JSON `Backend` lives in infrastructure; domain owns business
generation/repository capabilities and application owns execution contracts.

The domain provides `CharacterId`, named text value objects,
`Character`, a nonempty `CharacterCast` with unique ids, `StorySummary`, and bounded
`MajorEvents`. `CharacterCast` stores an `IndexMap<CharacterId, Character>`:
iteration preserves insertion order and lookup uses stable ids. Construction
first deduplicates exact records (id, name, and every detail) with an ordered set,
keeping the first occurrence. It then repairs remaining duplicate ids with
sequential suffixes (`-2`, `-3`, ...), preserving every distinct record. It reserves
all supplied ids before assigning suffixes so repairs cannot
take an id supplied by a later entry. Subsequent prompts must use these repaired
ids. This normalization is an intentional extension to calibre's behavior, not a
claim that calibre rejected duplicate input ids. Equal names or ids alone do not
establish that two people are the same. These construction steps make no LLM calls.
The first generation after cast selection (the opening turn) must additionally
request a cast-identity check using `reference/prompt-additions.toml`; this adds
instructions to an existing call, not a separate deduplication call. Preserve
distinct namesakes and reuse established ids rather than introducing aliases as
new characters. The implemented renderer includes the addition in the existing
opening call (PROMPTS-001). It cannot guarantee semantic deduplication or
delete/consolidate existing cast entries with the current SummaryUpdate schema.
An actual semantic consolidation operation would need an explicit future schema
and domain change; do not silently treat prose or name similarity as a merge command.
Cast equality includes order, unlike ordinary map equality. The merge uses this
map directly instead of rebuilding an id index for each turn.
Constructors establish stored-state invariants. Proposed deltas
remain permissive: absent ids/names/details may be ignored when they cannot
introduce a useful character. All character delta fields use `Option<NonblankType>`:
`None` means unchanged, and `Some` supplies a nonblank value. Boundary DTOs map blank
wire strings to `None`. Stored `CharacterDetails` has private fields and a checked
constructor requiring description or backstory; `Character::new` therefore returns
`Self` without rechecking that invariant. `updated()` returns a new valid value
without changing the original. It is infallible because a delta cannot erase
required fields or the existing cast. Required world/situation validation happens
when entering the domain, before merging.

`UpcomingEventsUpdate::{Keep, Replace}` expresses nullable wire-list semantics
inside the domain; implemented DTO mapping preserves omitted/null versus empty.
Optional world/name/id fields likewise represent normalized blank wire values;
this does not change the schemas sent to the model. `MajorEventLimit` is positive
and defaults to 30; the bounded event collection carries its limit through merges.
Matching follows the previously accepted Unicode-lowercase approximation to
Python casefold. No JSON or serde dependency has been added to the domain.

String newtypes distinguish normalized business text from verbatim exchange text.
`define_nonblank_string_type!` trims and rejects blank domain values;
`define_verbatim_string_type!` preserves every UTF-8 byte, including empty input,
and is used only for `RawResponse`, `Instructions`, and `RenderedPrompt`.
These diagnostic fields do not establish turn validity; typed turn fields do.
Transport stdout/stderr are a distinct, byte-backed (not `String`-backed) type,
`cyoa-application::diagnostics::TransportDiagnostics`, since a subprocess's diagnostic streams may contain
invalid UTF-8; `BackendError`'s variants each carry it separately from
`Generation`'s `raw_response` payload (Phase 1 item 2; see TEXT-001).

Domain modules include `limits.rs`, `world.rs`, `style.rs`, `turn.rs`, and
`game.rs`. Every limit (`MajorEventLimit`, `MaxGeneratedNpcs`, `ProseBridgeTurns`,
`MinPlayableCharacters`) is its own type, not an interchangeable `usize`, gathered
into a `Limits` value that `GameState` owns. It retains `original_limits` from game
creation separately from its active settings. `GameState::restore` takes an explicit
`RestoreLimits::{Current(Limits), Original}` policy and rebinds every stored summary's
event cap to the selected settings, retaining only the newest events that fit.
This includes snapshots reached by rewind and later commits; an empty log's opening
summary uses the same cap. Raising a cap cannot recover discarded events. Restoration
does not reapply generation-time cast filtering or minimums to an established world.
The prose bridge uses the selected active settings directly (review finding R5).
`WorldCast` deliberately departs from calibre's name-based deduplication: it removes
only complete, equal normalized records within each role, preserving first order.
Different records sharing a name survive, including NPCs sharing a playable name;
roles are not merged without identity evidence. NPCs are capped after exact deduplication,
including a zero cap, and the playable minimum is checked after exact deduplication.
Initial-summary construction assigns distinct IDs with suffixes. Regression tests
cover playable namesakes, NPC/playable namesakes, exact duplicates, and two NPC
Ajaxes surviving into the summary and receiving independent updates by ID (R1).
`World::select` validates a requested `PlayablePosition` and returns a `SelectedWorld`
that privately owns the world and its selection together. `GameState::start` and
`restore` accept this aggregate; no separately transferable checked index remains.
The world cannot be mutated through it, so subsequent access preserves the selection
invariant. Positions exposed for saving are unchecked requests when reused (R2). The
[2026-09-23 review](reviews/2026-09-23-domain-slice/README.md) records these findings,
reproductions, recommended repairs, and the completed zero-NPC-cap fix.

`StoryTurn` carries a `ChapterMarker::{Continue { title }, NewChapter { title }}`
rather than calibre's separate `starts_new_chapter`/`chapter_title` fields, so the
two cannot disagree. This is also where the port **deliberately extends** calibre:
calibre's `chapter_titles` reads a chapter's title only from its first turn: here,
a chapter's effective title is the *last* `Some` title among any of its turns, so
any turn can retitle its chapter, not only the one that opened it (`None` leaves
the current title, or the "Chapter N" fallback, alone). Chapter membership itself
is **not stored** anywhere: turn `i` opens a new chapter iff `i > 0` and its marker
is `NewChapter` (the first turn can never open one, matching calibre), so
`GameState::chapters()`/`prose_context()` derive membership directly from the
marker sequence instead of a stored chapter index.
`commit_turn` computes each post-turn summary, while `restore` reconciles saved
snapshots' event caps without replaying deltas or rewriting character history.
`commit_turn` has an
infallible signature because every check `validated_turn` performed in calibre is already
carried by `StoryTurn`'s field types (a blank narrative or zero surviving quick
actions cannot be constructed), and `rewind` takes a `TurnCount` (`NonZeroUsize`)
so its only remaining failure is "more than exist". `selected_quick_actions` is
ported as `QuickActions::select`, using `IndexMap` for the one-action-per-kind
preference while preserving the original order of selected actions.
`apply_character_edits` is intentionally not yet ported.

## Type design

### Rust domain modeling requirements

Preserve the Python engine's behavior, while expressing the implementation in
idiomatic Rust rather than translating Python's structure mechanically. Use the
type system to make invalid states unrepresentable wherever practical; this is a
general architectural requirement, not just a request for runtime validation.

- Prefer domain-specific types over bare primitives in domain interfaces and
  stored state. Distinct concepts such as character ids, chapter indices, and
  token counts should have named types rather than interchangeable strings or
  integers. Ordinary primitives remain appropriate inside these types and for
  incidental implementation details.
- Semantic wrappers or aliases are acceptable even without extra validation.
  An alias documents intent but does not establish a distinct Rust type: use a
  newtype when accidentally mixing two concepts should be a compile error.
- Where values have invariants, use private fields and checked constructors.
  Expose accessors and operations that preserve those invariants; do not provide
  mutation or deserialization paths that bypass them.
- Represent mutually exclusive states with enums whose variants carry exactly
  the data each state needs. Avoid independent flags and optional fields that
  permit contradictory combinations.
- Use marker types / typestate where legal transitions can usefully be enforced
  at compile time. Use runtime enums for state machines driven by runtime events,
  such as the TUI; typestate is an available technique, not a requirement to
  parameterize every state machine.
- Derive redundant data from a single source where possible. When retaining both
  raw and parsed data, construct them together and prevent independent mutation.
- **Prefer functions that consume a value and return the transformed result
  over functions that mutate through `&mut`.** A caller should be able to read
  `let x = f(x, ..)` as "the new `x`", not have to trust that some other
  function silently changed the `x` it already had. This applies to free
  functions and helpers operating on a value someone just built or already
  owns outright (schema/DTO adapters, TOML merges, prose accumulators, a
  bounded collection's own `retain`/rebind operations). It does not apply to
  `&mut self` methods on the type's own inherent `impl` (e.g. `GameState`'s
  `commit_turn`/`rewind`/`set_style`, or a backend adapter's `&mut self`
  handle to a live resource): a method is owned by the struct it mutates, so
  it is context-aware by definition — the type's own invariants bound what
  it can do to itself — which makes it legible and not prone to the "did
  something silently change this?" bug class a free function's `&mut`
  parameter invites. The value being transformed does not need to be small
  for the free-function rule to apply: taking it by value only moves it, it
  never clones it, so there is no performance cost to weigh against the
  clarity gain.
- Validate untrusted input at boundaries. Static guarantees begin after that
  validation; a typed backend response alone does not establish schema or game
  validity. Preserve raw diagnostics on failure and the engine's error-as-value,
  no-automatic-retry, state-untouched-on-error behavior.
- Test important runtime invariants and use compile-fail examples where useful
  to demonstrate operations the public API deliberately forbids.

These requirements do not call for mechanically duplicated types,
a generic patch framework, or stricter rejection of model output than calibre's
behavior requires. Keep external representations serde-compatible, preserve defaults and
the `None` versus empty-list distinction, and normalize recoverable model output
as specified below.

**Domain types and boundary DTOs have distinct responsibilities.** Use separate
vendor/save DTOs where necessary to preserve tolerant wire behavior and strong
domain invariants. Share types only where their constraints match. Normalization
(trim/dedup/cap) and rejection retain calibre's semantics; mapping into domain
types must pass through invariant-preserving constructors or operations.

**Generated-response boundaries:** preserve the source distinction between
required and defaulted fields. Defaults must not weaken required wire fields.
Save DTOs separately enforce versioned restoration invariants; tolerant model
normalization is not permission to repair stored history.

Keep the four style keys as **flat fields in the saved game representation**, not a nested struct — calibre's
stated reason (`cyoa.py:455`): adding a fifth style then needs no migration.

## Schema generation

**Use native structured output in each CLI backend. Do not port calibre's TypeScript
interface renderer** (`structured.py:243`) — that exists only because calibre must support
providers with no structured-output mode. Both supported backends have one, so the fallback
interface-rendering subsystem is unnecessary.

Split ownership:

- **Structure** (field names, types, order, nesting) — owned by the Rust structs via
  `#[derive(JsonSchema)]`. It cannot live in TOML because it must match what serde will
  deserialize; divergence is a runtime parse failure.
- **Descriptions** (calibre's `Annotated[str, '...']` prose) — owned by
  `schema_docs.toml`, keyed by dotted field path. These are prompt text you will tune at
  2am and they have zero coupling to the deserializer.

At startup, walk the schemars `Schema` and inject descriptions from the map.

The schema-description coverage regression detects drift:

```rust
#[test]
fn schema_docs_cover_every_field_and_no_others() {
    // assert_eq! rust field paths == toml doc keys, both directions
}
```

Rename a field → fails. Add one → fails until documented. Stale key → fails. This is
strictly better than calibre, where a description can rot into inaccuracy unnoticed.

**Property order is load-bearing.** `serde_json::Map` is a `BTreeMap` (alphabetical) unless
you enable `serde_json/preserve_order`. `narrative` must be the first property or streaming
is pointless — alphabetically it would be third. Enable the feature and add a test asserting
`StoryTurn`'s first property is `narrative`.

Schemas and tolerant wire DTOs live in
`cyoa-infrastructure/src/generation/{wire,schema}.rs`. Domain stays serde-free.
Both live backends use native structured output; per-backend compatibility
adaptation starts from a copy of the shared schema (ARCH-003). Exact observed
constraints are documented in the backend references.

## Streaming

Infrastructure's `StreamingStringField` extracts a root narrative string from
valid UTF-8 JSON fragments without treating partial JSON as an accepted turn.
It handles escaped text, surrogate pairs, leading fences and incomplete fields.
The complete response is independently decoded and validated before acceptance.

Claude's codec forwards eligible StructuredOutput deltas; Codex's supported
profile supplies a complete payload. Both go through the same narrative-preview
contract. Vendor-neutral supervision frames opaque byte records with finite work
and output bounds; each codec owns UTF-8/JSON and protocol interpretation.
Blocking line readers would defeat silent-child cancellation and backpressure
limits, so they are not the production transport design.

Registered scanner tests cover chunk splits, escapes, field position, incomplete
input and whole/chunked equivalence. Process, codec and live-backend evidence stay
separate from those scanner tests.

## Future TUI design rationale

A full-screen TUI remains unimplemented. It will drive the existing application
commands and borrowed views; application retains canonical state and acceptance
policy. Infrastructure retains worker and subprocess ownership. Terminal event
handling, rendering, output completion and restoration belong to presentation.

The retained performance requirement is a wrapped-line narrative cache, rebuilt
on resize, with a separately updated preview tail. Rewrapping the entire accepted
story on every streamed fragment would make long sessions expensive. Batch preview
updates, use display widths rather than byte lengths and retain scroll/follow
state. Layout, widgets and key bindings should be specified in the feature issue
rather than treated as an already-approved UI implementation.

## TOML prompt externalization

`GenerationTemplates::bundled()` owns structurally validated bundled TOML, compiled
Minijinja templates and output schemas. Strict undefined-variable handling and
representative render tests catch structural drift; rendering remains fallible.
Instructions, prompt and schema come from the same instance. Domain values supply
active limits after restoration rather than independent global defaults.

Public arbitrary XDG overrides are not implemented. PROMPTS-003 requires validation
of the complete effective configuration before exposing them; existing structural
checks and test-only merge helpers do not meet that requirement.

Prompt prose describes field meaning rather than demanding JSON formatting. Native
structured output supplies the transport format, and narrative-first property order
supports preview extraction. Reference TOML preserves original Calibre text; the
loaded defaults live under `cyoa-infrastructure/src/generation/defaults/`.

## Persistence

Version-one save DTOs are separate from domain types. Decoding validates stored
snapshots without replaying or repairing accepted history. Original limits remain
recorded and restoration explicitly selects original or current active limits.

Application owns autosave, recovery, admission and final-save policy; infrastructure
owns worker threads, bounded helper processes and atomic filesystem operations.
Exact prepared-write evidence survives uncertain outcomes so reconciliation uses
the same document. Backup recovery is explicit and preserves the original slot.

The [persistence design reference](docs/plans/phase2-persistence.md) retains the
failure and durability rationale; the
[acceptance audit](reviews/2026-10-05-persistence-s7/README.md) records verification
and its limits. Physical power-loss durability on arbitrary filesystems is not
established by process-kill tests.

## Future export design rationale

Export is unimplemented and outside the current MVP.

**Markdown** — straight string building, no crate. Title, brief, prologue (world
description), dramatis personae, then per chapter: heading, and per turn the player input as
a blockquote followed by the narrative.

**EPUB** — `epub-builder` + `pulldown-cmark`. Port the structure of
`gui2/cyoa/epub.py`: `prologue.xhtml`, `dramatis-personae.xhtml`, one
`chapter-NNN.xhtml` per chapter, and `EPUB_CSS` (`epub.py:71`) copied verbatim — it already
handles the floating-portrait layout you will want when images land. Metadata: title from
`world.title`, author from `$USER` (as `epub.py:199` does), tag `CYOA`.

In both: the cast comes from `current_summary().characters` (protagonist first), **not** from
`world` — the AI introduces characters as the story goes. That is `cast_of()` at
`epub.py:307`. Skip the generated cover in v1 (calibre's uses its own cover machinery).

## Testing

2026-10-03 user decision: Nextest is the workspace runtime runner in the shared
local/CI gate, using its `workspace` profile with no retries and no fail-fast.
Cargo still runs every doctest/compile-fail example and checks registered-test
presence. Both existing mutation gates remain mandatory, with domain mutation
testing limited to `cyoa-core` and its separate timeout profile (TESTING-001).

2026-10-03 user-authorized headless backpressure repair (PRODUCT-001/STREAM-001):
temporary full stdout/stderr pipes now retain output while the event loop observes
input, SIGINT and worker completion. Raw descriptor writes avoid hidden buffering.
Per-stream queues cap pending output (including a render burst) at 1 MiB, use a
one-second no-progress timeout, and preserve exact per-stream ordering. Successful
close requires a final drain within one absolute second after worker join;
overflow/broken pipes/stalls remain errors. Oversized individual narrative or
diagnostic displays may exceed the render-burst cap even with a healthy reader;
vendor capture limits stay unchanged. See the decision catalog and regression
registry for the precise policy and evidence.

Explicit user decision (2026-10-03): automated Rust mutation testing is required
for the domain's own tests. `scripts/check_domain_mutations.sh` runs pinned
cargo-mutants/nextest on `cyoa-core` within the contract gate. Keep the existing
handwritten mutations for the wider harness; equivalent automated scrutiny of
integration/infrastructure is not required. Reject survivors and review each
behavior-equivalent exclusion. Preserve compiler-invalid, assertion-failure and
nontermination evidence separately; never claim universal mutation-proofness.
See TESTING-001 and [domain mutation testing](docs/testing/domain-mutations.md).

Project-contract regressions have priority over Python differential expectations.
Every recorded implemented deviation must retain its tests in
`docs/decisions/required-tests.json`; deleting, ignoring, or moving a required test
without updating that registry fails the shared contract gate. Keep expected values
independent of Python for these cases. Run `bash scripts/check_contracts.sh` for
the registry check, workspace tests/doc tests, and architecture boundaries together.

## Build order

The scripted engine, real CLI backends/headless play, persistence and
behavior-preserving application ownership cleanup are complete. The existing REPL
is the lean MVP. No next feature slice is selected. Consult the
[roadmap](docs/plans/mvp-and-roadmap.md) and each Partial contract's `Remaining:`
entry before proposing work; future TUI/export obligations do not make the old
phase order a current work instruction.
