# Issue tracker

The owner's existing `pm` board is the source of truth for specs, tasks, status, and dependencies.
Run `pm summary` from a board-connected checkout. If the board is unavailable, surface the blocker
before publishing or updating a task.

## Read or publish work

- Read a task with `pm show T-NNN` and open its task file for the full Goal, Understanding,
  Checklist, and Log. Follow existing links for the source spec or external report.
- Put an approved spec in the task's Goal and Understanding, or link its existing spec there.
  Reuse an existing task for the same work. For new work use `pm task new --title "<title>"`.
- Create implementation tickets in dependency order using `pm task new`. Use `--deps T-NNN,T-NNN`
  for actual blockers and `--links T-NNN` for the parent spec task. Keep each implementation
  ticket scoped to one branch and one PR.
- Use `pm ready` to check readiness, `pm claim T-NNN` to take work, and `pm log` to record
  progress and the next step. Apply the existing [triage rules](triage-labels.md).

GitHub Issues are an intake channel for external reports and a reference for tasks already linked
to them. Track new internal work on the board. Pull requests serve review and delivery.

## Wayfinding operations

- Keep the map in a `pm` task with the marker `wayfinder:map` in Understanding. Link decision
  tasks back to the map with `--links T-NNN` and record their `wayfinder:<type>` marker in
  Understanding. Use `--deps` for blocking decisions.
- Find the frontier with `pm ready --all` and filter to decision tasks linked to the map.
  Claim a decision before starting it.
- Record the answer in the decision task and link back to it from the map's decision summary.
  Use `pm done T-NNN --no-merge` for a resolved decision with no code to merge.
