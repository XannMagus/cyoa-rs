# Persistence design and failure guarantees

Persistence is implemented. This reference explains the ownership, durability and
recovery decisions behind the current code; it is not an implementation work queue.
[Project contracts](../decisions/README.md) and the
[required-test registry](../decisions/required-tests.json) define precise behavior
and executable obligations. Dated verification is in the
[acceptance audit](../../reviews/2026-10-05-persistence-s7/README.md).

## Ownership and interfaces

- Domain owns save identities, revisions, snapshots and business repository
  capabilities in [persistence.rs](../../cyoa-core/src/persistence.rs).
- Application owns typed commands/queries and the repository execution context in
  [persistence.rs](../../cyoa-application/src/persistence.rs). Its
  [PersistedSession](../../cyoa-application/src/session_persistence.rs) coordinates
  admission, canonical state, autosave, recovery and shutdown.
- Infrastructure owns the [codec](../../cyoa-infrastructure/src/persistence/codec.rs),
  private DTOs/prepared documents, [local repository](../../cyoa-infrastructure/src/persistence/repository.rs),
  [helper protocol](../../cyoa-infrastructure/src/persistence/helper.rs) and
  [storage worker](../../cyoa-infrastructure/src/execution/storage.rs).
- Presentation parses commands and renders borrowed views and notifications.
  The executable supplies concrete generation and storage adapters.

Application retains an opaque immutable `PendingWrite`, not serialized bytes.
Only the creating infrastructure adapter can recover the private prepared document.
Every mutating repository request must publish that exact preparation through its
required observer before mutation. The storage runner retains its own evidence
across worker failure so a fresh repository can reconcile the same attempt.

## Execution and bounded work

### Scheduling choice

A Rust thread cannot cancel an arbitrary blocked filesystem call. Storage therefore
runs in two stages: an owned worker keeps preparation and JSON work off the terminal
loop, then a bounded child of the same executable performs the filesystem operation.
The child uses the private `--cyoa-storage-helper-v1` mode, before ordinary CLI
parsing or inference authentication. No vendor credentials are needed for storage.

The supervisor bounds deadlines and stdout/stderr and owns child cleanup. Polling
returns without joining a live worker. A terminal completion means the worker has
joined; it does not by itself mean application acceptance or durable publication.
Those are separate outcomes. Only one storage request runs at a time, retaining
finite pending snapshots and explicit operation identity.

## Paths and concurrent access

An explicit absolute data directory overrides the platform data location. Save IDs
are checked identities, not arbitrary paths. The Linux filesystem boundary uses
private directories, directory-relative operations and no-follow checks to reject
unsafe filesystem shapes. A stable per-slot lock serializes reads and writes.

Locking alone does not stop a later writer from replacing another writer's accepted
save. Replace therefore also checks the expected SHA-256 content stamp under that
lock. Slot names combine a readable title slug and random identity. Save-copy and
explicit backup recovery allocate fresh slots.

## Version 1 schema, mapping and compatibility

The Rust save envelope is version one. It records metadata, story source and game
state, including original/active limits, cast order and IDs, selection, turn records,
chapter markers and saved summary snapshots. Wire/save DTOs are separate from the
serde-free domain. The implementation, rather than a duplicated field inventory,
lives in [dto.rs](../../cyoa-infrastructure/src/persistence/dto.rs).

### Validation and history authority

Loading validates the complete document before replacing a session. Duplicate keys,
invalid identities/references, invalid business values, oversized documents and
unsupported future versions are rejected. Stored business text must already be
normalized; loading does not silently trim, deduplicate, reidentify or prune history.
Audit strings preserve their decoded UTF-8 contents, including whitespace.

Each stored post-turn summary is authoritative. Reconstruction validates snapshots
without replaying deltas through `commit_turn`, which could reinterpret accepted
history under different merge behavior. Selection is checked against the restored
world. Restoring a saved cast does not reapply generation-time cast limits.

Restore explicitly chooses original or current limits. Original creation settings
remain recorded; the active event cap applies to every retained snapshot and later
rewind/commit. Increasing a cap cannot recover already discarded events. Unknown
optional fields are reported when they cannot survive re-save, rather than being
presented as fully supported features.

### Migration scaffold and optional evolution

Only version one has shipped. The migration dispatcher has synthetic tests, not
support for an earlier Rust or Calibre save format. Future versions fail explicitly.
A future incompatible model needs a reviewed format-transition decision and tests;
the current design does not authorize dropping compatibility silently.

Story source is live generation or a named fixed demo. Live saves are vendor-neutral;
loading does not automatically select or authenticate an inference backend. Demo
saves validate scenario identity and admitted passage count. Source mismatches are
explicit errors; demo exhaustion never falls back to live inference.

## 5. Atomic replacement, backups and uncertain outcomes

Publication writes a complete private temporary file and synchronizes it before
rename. A validated preceding primary is retained as backup. Rename and directory
synchronization establish different facts: the new file can be visible before its
durability has been acknowledged. Every failure reports what is known instead of
collapsing those states into a generic unsuccessful write.

First publication uses `RENAME_NOREPLACE`; only a filesystem rejecting that flag
permits the documented in-lock occupancy recheck and plain-rename fallback. A
hard-link fallback is forbidden. A corrupt primary cannot rotate over a good backup.
Temp cleanup is bounded to recognized files belonging to the locked slot.

| Outcome | Session/recovery implication |
| --- | --- |
| Rejected before mutation | Existing primary and binding remain authoritative. |
| Conflict under slot lock | Report the conflicting state; do not overwrite it. |
| Failure before publication | Preserve preparation and report the observed disk state. |
| Replacement visible, durability uncertain | Keep the exact prepared attempt; do not mark the session clean. |
| Matching successful receipt | Acknowledge that request/revision and update binding. |
| Worker failure | Retained preparation permits reconciliation through a fresh worker/repository. |
| Corrupt primary with valid backup | Explicit recovery creates a fresh slot, preserving originals. |

Reconciliation compares observed disk contents with both the expected prior stamp
and intended stamp. It never invents a fresh timestamp, random ID or encoded document
for the same attempt. A failed save-copy cannot discard an earlier uncertain write
or switch the session's binding on failure.

Process-kill tests exercise these boundaries on Linux. They do not prove physical
power-loss durability on arbitrary filesystems or hardware.

## Commands, session transitions and shutdown

CLI syntax and examples are maintained in [README.md](../../README.md#play-headless-linux)
and `cyoa --help`. List/inspect are read-only repository queries and require no
inference executable. Every load requires an explicit limits policy; backup use is
explicit. `/inspect` describes the canonical session, whereas saved-document
inspection and diagnostics serve distinct purposes.

### Admission and transitions

Canonical game changes and durable saves are separate. A committed turn remains
accepted if its autosave fails, but further state-changing play is blocked until
storage is resolved. Rejected, cancelled or stale generation cannot trigger an
autosave. Storage retry never regenerates a turn.

Selecting a protagonist establishes a zero-turn game, saves it, then starts one
opening request. A failed initial save blocks that opening. Rewind changes the
canonical game and requires saving the rewound revision before another generation.
Load validates source, history and restore policy before replacing the session;
a failed load preserves the previous game. Storage replies are accepted only for
the current request and revision.

Shutdown stops/joins generation, settles outstanding storage and performs the
bounded final save when needed. An earlier I/O or worker failure is not erased by
a later successful save. Application completion excludes terminal output draining
and descriptor restoration: those remain the frontend's responsibility.

## Verification and scope

The [contract registry](../decisions/required-tests.json) names the actual domain,
codec, repository, helper, session and binary acceptance tests. The shared
`bash scripts/check_contracts.sh` gate also checks inward dependencies and both
mutation suites. Proposed test names from an old plan are not enforcement.

Current obligations include ARCH-001/002, STATE-001, IDENTITY-001/002, TEXT-001/002,
LIMITS-001, CHAPTER-001, PRODUCT-001 and STREAM-001. TUI, export, Calibre save import,
arbitrary prompt overrides, unfinished setup saves and cross-restart recovery of an
in-memory uncertain-attempt handle remain outside the implemented persistence scope.
