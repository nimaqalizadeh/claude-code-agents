# Comparison — after running all five modes

Fill this in **after** you've worked through all five `OBSERVATIONS.md` files. Use plain prose; one sentence per cell is plenty.

## The table

| Mode | What I gave up by using it | What I gained vs. plain `claude` | Task I'd use it for next | Primary on-disk artifacts |
|------|---------------------------|----------------------------------|--------------------------|---------------------------|
| Subagents     | | | | |
| Worktrees     | | | | |
| Agent view    | | | | |
| Agent teams   | | | | |
| /batch        | | | | |

> Cheat-sheet for the rightmost column lives in [ON-DISK.md](ON-DISK.md). Fill in *your own* observations here — not a copy-paste of that table. If the paths you saw differed from what ON-DISK.md predicted, record what you actually found.

## Sanity check

- [ ] No two rows in the "Task I'd use it for next" column are identical. If two are, go back and re-run the weaker mode's exercise with a sharper task — its `app/` git history will be your fresh evidence.
- [ ] The "What I gained" column is **different** for every row. If "stays out of main context" shows up twice, you collapsed two modes that aren't the same thing.
- [ ] The "What I gave up" column is honest. Every mode costs *something* — tokens, ceremony, attention, control. If a row says "nothing," look harder.
- [ ] The rightmost on-disk column shows **different artifacts** for every row. Four rows that say "worktrees" miss the point — what makes each mode distinct is the *combination* of artifacts (e.g. worktrees + transcripts + a coordinator file, vs. worktrees + transcripts alone).

## One-paragraph summary (your own words)

> Write 3–5 sentences answering: *if a teammate asked you "when do I reach for which of these five?", what would you say?*

(answer here)

## What surprised you?

> One or two things from the lab that didn't match what you expected from the docs.

(answer here)
