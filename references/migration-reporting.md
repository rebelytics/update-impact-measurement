# Migration progress reporting — reference for the update-impact-measurement skill (Eoghan Henn and contributors)

Load triggers: a progress update while the old and the new host are both live

Parent skill: **update-impact-measurement** (core `SKILL.md`), which carries the index naming when to load this file.

## Contents

- Reporting on a migration while both hosts are live

---

### Reporting on a migration while both hosts are live

A progress update sent while the old and the new host both answer compares
like with like, and the two hosts are one site until the old one is gone.
Rules for the update and the table it accompanies:

- **Clicks: old + new are one unit.** Every traffic comparison, ranking and
  before/after figure sums the two hosts, before the launch as well as after
  it (the new host contributes zero before). Ranking the new host on its own
  makes a clean hand-over read as a step down: it lands below where the old
  host stood alone.
- **Indexed-page counts stay per host.** The same page can be indexed on
  both hosts while canonicals are still being processed, so the sum
  double-counts and is not like for like with a single-host domain in the
  same table.
- **Windows match in length and weekday mix, against a pre-launch
  baseline.** Eleven days Thursday to Sunday against the same eleven weekdays
  before the launch — not the current period against a whole month.
- **Absolute change beside the percentage.** Small domains post large
  percentages on tiny bases; the migrated unit's gain can be the largest in
  absolute terms and still not top the % column.
- **A few control domains in the same table** — same platform, not migrated
  — so market drift over the window is visible beside the migration's own
  movement (when the combined pair is not a complete control, see "A series
  movement is not a finding until its control has run" in `references/update-impact.md`).
- **Before sending, check every comparative or superlative sentence against
  the table it sits above** ("more indexed than any other", "well ahead of
  the old host's best level"): the draft's claims drift from the figures
  between revisions, and a sentence that was true of an earlier table reads
  as true of the current one.
