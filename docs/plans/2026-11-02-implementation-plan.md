# Implementation plan for review

**Scope:** Future design material for deferred capabilities. The existing REPL is
already the lean MVP; this proposal is not the selected next implementation slice.
Review it against the [current roadmap](mvp-and-roadmap.md) and accepted decisions
before using it.

Status: **proposed**, 2026-11-02. No implementation authorization inferred.
The behavior-preserving architecture cleanup is complete. The remaining feature
slices are proposals requiring scope review, not an implementation sequence. Detailed design:
[technical contract](2026-11-02-technical-contract.md). Product authority:
[accepted decisions](../decisions/2026-10-30-roleplay-and-session.md).

## Readable plan

The existing session library and infrastructure execution boundaries are implemented.
Future gameplay capabilities can use those boundaries; their scope and order must
be selected before implementation. Comfortable REPL editing/history/completion
and a TUI remain future presentation work.

The proposed model would store rules and typed sheets, established actors with
stable IDs, truth versus character beliefs, shared time, life/POV transitions and
branching history. The AI proposes fictional outcomes; the program accepts checked
records and owns saving/recovery. Setup character questions and OOC questions are
separate use cases. OOC guidance can offer an action, but never performs it without
explicit player intent. Death is saved before the independent succession process.

Retained branches make recorded actions replayable without inference. All state,
including off-screen developments and POV, rewinds together. Succession uses a
persisted narrator-ranked order and two fictional rotations; technical failures
pause on the same candidate for explicit retry.

The replay/settings review is now settled: preserve established outcomes except
where changed settings reasonably affect them, allowing prose rewriting and
selective consequence regeneration. Mechanical successes generally remain fixed;
roleplay-dependent adjudication may be revisited. C4 records the resulting design work.

## Slices and dependencies

These are reviewable implementation slices, not tickets already created. Each
has a concrete stopping point, required evidence and no hidden permission to
weaken tests. The suggested new test names are acceptance specifications only,
not registered tests or claims of existing enforcement.

| Slice | Depends on | Scope and completion evidence |
| --- | --- | --- |
| F1 Domain records | Completed cleanup; feature scope review | Checked typed stats, groups/variants, actor IDs, knowledge, snapshots/time/history and legal outcome states; independently tested without vendors/storage |
| F2 Expanded codec | F1 | New versioned save envelope for expanded model, strict restore and branch validation; explicit transition from the implemented version-one format; existing atomic storage and recovery unchanged |
| F3 Setup and establishment | F1–F2 | Brief -> concise world review -> rules/candidates; optional macro-level character questions; conditional creation; narrator resolves variants; save zero-action state before one opening |
| F4 Shared-world action | F3 | Atomic action/sheet/time/knowledge/off-screen acceptance, cadence notices, continuing/fatal outcomes and autosave through headless |
| F5 OOC and offered actions | F4 | `/ooc` and `/hrp`, knowledge-safe answers, attemptability/estimated likelihood, explicit separate action confirmation, persisted exchange ancestry |
| F6 Branch rewind and replay | F4–F5 | Whole-state action rewind, retained branches, exact recorded replay, stale-offer rejection, discarded OOC exclusion, save/reload evidence |
| F7 Succession | F4, F6 | Accepted death and persisted search, narrator order, two rotations, technical-failure pause, handoff/end, rewind/replay through all intermediate states |
| F8 End-to-end parity gate | F3–F7 | Expanded scripted demo and both real adapter fixture paths; own authenticated backend live evidence, handoff for other backend; full contract/mutation gate |
| P1 REPL ergonomics | Completed cleanup; F8 if the full feature proposal is selected | Line editing/history/completion/help around working application use cases; public editing capabilities only after their own specified authority |
| P2 TUI | P1 | Shared application interface, play screen then lifecycle; preserve prior TUI/export/image pending obligations |

F1 defines target domain contracts first; F2–F7 wire capabilities without redesigning
those contracts casually. Keep dependent incomplete paths inaccessible until their
own acceptance is ready. No second permanent legacy game model. Temporary internal
feature staging must not expose half-supported new saves as stable gameplay.

The completed cleanup preserves current behavior and fixtures, including the
nine-request Phase 0 scenario. F1 onward deliberately changes the game/format and
requires contract amendments grounded in the accepted decisions.
The expanded scenario is additional coverage; its request count is independently
specified, not silently substituted for the old count during refactoring.

## Acceptance specifications by slice

### F1–F2: establish valid records and restoration

- `stat_values_match_definition_and_resource_bounds`: every kind, decimal equality/
  overflow, optional versus missing, false versus absent, invalid choice, duplicate
  patch targets and atomic definition+sheet additions.
- `variant_groups_keep_namesakes_and_establish_exactly_one_version_per_person`;
  `pov_changes_preserve_actor_ids_and_ordinary_npcs_need_no_roster_sheet`.
- `false_belief_never_replaces_world_truth_or_leaks_through_player_view`;
  `active_phase_requires_living_roster_member_and_finished_can_have_nonempty_cast`.
- `restore_rejects_cycles_bad_references_incoherent_pov_and_invalid_search_cursor`;
  `restored_archive_and_all_retained_branches_roundtrip_without_inference`;
  `unsupported_development_format_fails_before_auth_or_session_replacement`.
- Retain byte-exact audit, strict duplicate-key handling, save metadata checks,
  current/original restore policy and all local/supervised storage crash tests.

### F3–F4: complete setup and one shared-world action

- `candidate_questions_need_no_pov_and_cannot_choose_or_collapse_variants`;
  `setup_revision_rejects_old_answers_after_outline_change`;
  `predefined_only_rejects_creation_before_inference`.
- `created_protagonist_preserves_initial_successor_roster`;
  `selection_exposes_brief_and_short_cards_not_secret_biographies`;
  `established_zero_action_save_precedes_one_opening_and_failed_save_blocks_it`.
- `action_accepts_sheet_clock_knowledge_and_offscreen_changes_atomically`;
  `failed_cancelled_or_stale_action_preserves_complete_snapshot`;
  `cadence_notice_occurs_initially_and_only_when_duration_changes`.
- `fatal_outcome_has_no_fake_actions_while_continuing_requires_quick_actions`;
  preserve kind diversity, unknown-action-kind tolerance, chapters/retitling,
  bridge context, blank/nullable prose delta semantics and limits.

### F5–F7: OOC, history and death

- `ooc_aliases_share_intent_and_unmarked_question_is_an_action`;
  `ooc_can_offer_attempt_but_never_changes_clock_or_sheet`;
  `unknown_likelihood_and_secret_obstacle_do_not_become_exact_probability`;
  `perform_offer_requires_explicit_current_offer_and_normal_action_admission`.
- `ooc_save_failure_preserves_accepted_answer_and_never_runs_offered_action`;
  `rewind_discards_future_ooc_context_even_when_replay_revisits_same_node`.
- `rewind_one_restores_action_parent_and_all_successor_consequences`;
  `repeated_exact_action_reuses_stored_outcome_without_generator_call`;
  `different_action_branches_without_sibling_memory_or_overwrite`;
  `partial_replayed_chain_resumes_only_unrecorded_continuation`.
- `death_is_saved_before_any_successor_request`;
  `two_complete_fictional_rotations_finish_once_and_preserve_attempt_evidence`;
  `timeout_invalid_response_cancel_and_spawn_failure_do_not_consume_attempt`;
  `no_survivors_ends_without_ranking_call`;
  `handoff_keeps_clock_actor_identity_sheets_and_existing_knowledge`.
- `restart_after_each_accepted_cursor_step_continues_from_exact_candidate`;
  `failed_cursor_autosave_blocks_rotation_until_reconciliation`.

### F8: complete playable evidence

Use a frozen scripted adventure with two candidate versions of one person, a
distinct namesake, ordinary NPCs, optional creation, false beliefs, numeric/resource
and nonnumeric stats, off-screen consequences, OOC action guidance, a failed
generation, rewind/replay and death/handoff through a failed candidate attempt.
Acceptance asserts current context and disk state, not only displayed narrative.
Include no-survivor and two-exhausted-rotation terminal scenarios separately.

Replay with chunked and complete-only generators, both production adapters over
synthetic children, and shipped headless commands. These are not live observations.
Each authenticated backend session runs its own bounded live new-schema/setup/
action/OOC/succession probes, preserving observed version/argv/transcripts and
confirmed versus open questions. Neither backend is primary; no unrun claim is
confirmed. A missing second live gate is a reported remaining release obligation,
not evidence fabricated by the other backend's session.

Run pinned Nextest workspace runtime checks, Cargo doctests/compile-fail examples,
registered-test presence, architecture checks, 45 handwritten mutations (updated
when targets move) and automated domain-only mutations through
`bash scripts/check_contracts.sh`. Never count compiler failures or stale patches
as detected regressions, or allowlist behavior-changing survivors.

## Review-sensitive points and unresolved conflicts

**C1 — Stable identity versus fixed protagonist role.** Accepted succession requires
the role to move without actor identity changing. The design replaces the fixed-ID
assumption in setup/prompt/save while retaining STATE-001/IDENTITY membership and
stability guarantees. Review the replacement interface before F1; don't weaken
those invariants to make a POV setter easy.

**C2 — Terminal outcomes versus mandatory suggestions.** Existing StoryTurn admits
only nonempty QuickActions. Accepted death/end behavior needs distinct outcome
variants. Keep continuing turns unchanged and add terminal-specific tests. This
is an explicit lifecycle extension, not permission to accept any empty action list.

**C3 — Retained branches versus old linear rewind/format.** Accepted tree/replay
changes truncation and no-legacy requirements remove v1 read-compatibility duty.
Migrate feature-level fixtures/contracts/metadata together in F2/F6. Preserve
unrelated malformed-input, exact-audit, restoration and storage guarantees. This
refinement alone does not alter existing expected results.

**C4 — Selective replay after settings changes (product direction settled).**
Preserve unaffected events and mechanical resolution; presentation can change,
severity can affect consequences, and roleplay-based success may be revisited
when reasonably affected. Preserve old branches. The prior blanket settings-key
proposal is rejected by the user's clarification. Implementation needs recorded
resolution basis and consequence dependencies, plus tests proving prose rewrites
cannot mutate facts and affected consequences cannot silently overwrite branches.
Memory-limit rebinding still obeys LIMITS-001 without itself rerolling outcomes.

**C5 — Actor knowledge versus narrator-generated prose.** Structurally safe views
cannot prove the narrator's answer/preview lacks semantic spoilers. This is a
capability limit to evaluate, not a reason to leak full private state in views.
Adversarial tests/live evidence must not be described as universal guarantees.

**C6 — Protected memory and capacity.** New rules/sheets/branches grow state and
existing save byte caps apply. Do not invent an automatic forgetting/compaction
policy that erases accepted facts or drops required sheets. Implement measured
limits and explicit errors; alternate product behavior needs review if needed.

**C7 — Editing authority.** Character editing is a promised eventual power-user
capability, but exact scope/history effects remain unspecified. Do not expose
unrestricted editing as part of the refactor. It needs its own use-case refinement
before P1 claims complete coverage of editing. Existing implemented editing and session boundaries remain unchanged.

The fixed-hero/minimum issue is resolved technically by counting candidate versions
before explicit group collapse, rather than silently changing the minimum. Review
that interpretation in F1 alongside examples, not as a request to invent more NPCs.

## Next action

Select and review a bounded feature slice against the current roadmap before
implementation. The architecture migration is complete; it is not a prerequisite
still waiting to be started. The future design points do not authorize
behavioral changes or changes to registered expectations.
