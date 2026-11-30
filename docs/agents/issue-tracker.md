# Issue tracker: GitHub

Issues and specs live in GitHub Issues for `XannMagus/cyoa-rs`.
Use the `gh` CLI from this clone.

## Work lifecycle

New work is documented through an issue and a pull request, including work by the
sole contributor. Issues define the intended change; pull requests review its
implementation and evidence. Read-only questions and local audits do not need an
issue by themselves; create one when selecting follow-up work for implementation.

1. Start with an issue stating the problem, scope, acceptance criteria and relevant
   contract IDs. Separate accepted product requirements from proposed technical
   choices. Resolve scope-changing questions there before implementing them.
2. Create a focused branch from current `main`, associated with that issue. Keep
   commits atomic and self-contained; split unrelated changes into separate commits
   and, when independently reviewable, separate issues/PRs.
3. Update the issue when decisions or scope change. Amend current repository docs
   alongside implementation; an issue thread does not replace maintained contracts.
4. Open a PR against `main` linking the issue. Explain the resulting behavior,
   validation and remaining limitations. Use `Closes #N` when merging the PR should
   resolve the issue; use `Refs #N` for partial work.
5. Finish the issue after its acceptance criteria are met and the change is merged.
   Start the next task on its own branch rather than extending a completed branch.

Use checks appropriate to the change. Documentation-only work needs link and diff
review; implementation retains the required shared contract/mutation gate. Do not
claim tests or live-backend verification that were not run.

## Operations

- Create: `gh issue create --title "..." --body-file <file>`.
- Read: `gh issue view <number> --json number,title,body,labels,comments`.
- List: `gh issue list --state open --json number,title,body,labels`,
  with appropriate label filters.
- Comment: `gh issue comment <number> --body-file <file>`.
- Label: `gh issue edit <number> --add-label "..." --remove-label "..."`.
- Close: `gh issue close <number>`.
- Link a child: `gh issue edit <parent> --add-sub-issue <child>`.
  If unavailable, add `Part of #<parent>` to the child and a task-list
  link to the parent.

Write multiline bodies to a temporary file and use `--body-file`.
“Publish to the issue tracker” means create a GitHub issue.
“Fetch the relevant ticket” means read that issue.

## Pull requests as a review surface

Issues are the request/specification surface. PRs carry the concrete change for
review, with an issue link and validation; they do not replace the issue's scope.

## Wayfinding

When using Wayfinder, a map is an issue labelled `wayfinder:map`; its tickets are sub-issues
labelled `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`,
or `wayfinder:task`.

Record blockers through native GitHub issue dependencies, using database
issue IDs. If unavailable, use `Blocked by: #<number>` in the child body.
Select the first open, unassigned child in map order with no open blockers.
Claim it with `gh issue edit <number> --add-assignee @me`.
Resolve it with a findings comment, closure, and a context pointer in the
map’s Decisions-so-far.
