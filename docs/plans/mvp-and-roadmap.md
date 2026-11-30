# REPL MVP and future roleplay roadmap

The working Linux REPL is the lean MVP. The application ownership cleanup is
complete. No next feature has been selected. The
[accepted product decisions](../decisions/2026-10-30-roleplay-and-session.md)
preserve the requirements below without authorizing implementation. Deferred
requirements remain requirements for their future feature, not MVP prerequisites.

## Implemented MVP

- Brief → outline review/edit → cast selection → story play, with free-form input
  and suggested actions. A vague brief is sufficient; no interview is required.
- Two co-equal inference CLIs, bounded narrative previews, cancellation and
  explicit retry. Failed or cancelled generation cannot change accepted state.
- Local autosave, save-copy, load/list/inspect, explicit restore limits and backup
  recovery. Rewind truncates the accepted linear turn log; subsequent generation
  may vary. There is no retained branch tree or exact-replay cache.
- Application-owned canonical state and save policy behind shared commands/views;
  infrastructure owns execution and storage, presentation owns terminal interaction.

Current guarantees and coverage live in the [contracts](../decisions/README.md),
not in future proposals.

## Deferred REPL enhancements

These capabilities are not yet implemented and have no selected order:

- Generic typed stats and AI-managed rules/bookkeeping, without an engine-enforced
  rules language or generic scripting runtime.
- Character-limited narration, distinct narrator/player-facing memory and explicit
  `/ooc`/`/hrp` questions. OOC must not advance time or perform an offered action;
  likelihood guidance must respect the character's knowledge.
- Concise candidate disclosure and optional macro-level character questions.
- Line editing, history, completion and further discoverability/help improvements.
  Advanced editing needs a specified authority and history policy before exposure.

Structural validation cannot prove narrator arithmetic, adjudication or spoiler
avoidance correct. Evaluate those limits without claiming mechanical guarantees.

## Future roadmap: requirements remain intact

| Capability | Preserved requirement |
| --- | --- |
| Conversational brief builder | Optional chatbot-style interviewer discovers preferences and produces a brief for world generation; dedicated role/subagent is an implementation possibility |
| Rich character setup | Ruleset-dependent custom creation with optional concept only on that path; mixed distinct people and mutually exclusive variants; narrator resolves unchosen variants using excitement/intrigue/closure |
| Shared-world protagonist roster | Initial potential protagonists continue on one fictional timeline, together or separately; track off-screen outlines and rules state; ordinary NPCs need not all have playable sheets |
| Death and succession | Death commits independently; narrator chooses successor, no player browsing; knowledge-safe handoff; two fictional rotations, technical failures pause for explicit retry without consuming attempts; no survivor or exhausted search ends adventure |
| Formal knowledge model | Explicit truth versus beliefs/suspicions/uncertainty and per-character discovery, supporting deception and viewpoint changes |
| Branching history and exact replay | One linear active path in a retained history tree; repeat exact action under unchanged circumstances reuses recorded results; complete rewind includes time, sheets, off-screen world and succession |
| Selective replay after settings changes | Preserve unaffected events/mechanical success; permit prose changes; severity may change consequences and roleplay adjudication may alter success when justified; reevaluate affected dependent future while retaining original branch |
| Scriptable enforced rules | AI can devise rules expressible through a future supported script system; engine enforces mechanics per turn, storyteller retains its agreed DM role |
| TUI and GUI | Alternative presentations of shared application features; aesthetic/discoverability improvements don't move game policy into presentation |
| Export | Markdown/EPUB remain intended future work, outside REPL MVP |
| Other later polish/images | Existing future configuration/import/help/style/editing and disabled image seams remain documented; no need to implement nonessential additions to finish MVP |

The full [technical proposal](2026-11-02-technical-contract.md) and
[slice plan](2026-11-02-implementation-plan.md) remain design material for this
roadmap. They are not an all-or-nothing MVP work order. Update the implementation
sequence around a selected issue before starting feature work. No inference that
future requirements are cancelled simply because their implementation is deferred.

## Prompt evolution and licensing

Keep GPL-3.0-only and Calibre attribution. Relicensing is not a current priority.
Revisit inherited prompts when a selected feature needs different behavior, rather
than rewriting them solely to change licenses.

Review cast instructions that still emphasize image-ready descriptions despite
images being disabled, passage-length/style defaults, and repeated memory/identity
instructions across prompts and schema descriptions. Scope changes against the
accepted requirements before evaluating newly authored alternatives. Include the
hard-coded quick-action prose in `generation/templates/rendering.rs`, loaded
TOML, embedded starter briefs and expected request snapshots in that review.
Preserve domain guarantees and meaningful regression assertions; updated wording
alone establishes neither better fiction nor legal independence.

Original prompt/style/schema captures remain under `reference/`, and loaded
configuration under `cyoa-infrastructure/src/generation/defaults/`. Any future
relicensing assessment must consider retained prose and source-informed core
implementations separately; matching behavior alone does not settle derivation.
The `option-ext` dependency is retained with its MPL notice in
[NOTICE.md](../../NOTICE.md#option-ext-020); distribution packaging must carry the
relevant notices and source-access information.
