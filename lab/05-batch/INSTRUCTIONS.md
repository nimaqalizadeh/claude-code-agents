# Mode 05 — /batch

## In one line
A planned split of one large mechanical change into 5–30 worktree-isolated subagents that each produce a separate branch / pull request.

## Under the hood — what Claude actually stores on disk

`/batch` is a composition of primitives you've already seen — worktrees (Mode 02), session transcripts (Mode 00), and parallel subagents (Mode 01). The only *new* thing is **the upfront plan**, and even that lives in the main session's transcript rather than its own file.

- **The plan:** lives inside the main session's JSONL transcript — `/batch` prints it inline for your approval. No separate `~/.claude/batches/<id>/plan.json` or anything similar. Once approved, the split is encoded entirely in the branch/worktree topology.
- **Per-subagent worktrees:** `<repo>/.claude/worktrees/<batch-id>-<slice>/` — one per subagent. Standard git worktree.
- **Per-subagent branches:** `<repo>/.git/refs/heads/<batch-id>-<slice>` — typically prefixed (e.g. `batch/`).
- **Per-subagent transcripts:** N additional JSONLs in `~/.claude/projects/<encoded-cwd>/` — one per subagent, in addition to the main session's transcript.
- **PRs (if remote configured):** one PR per branch, pushed via `gh`. The PR metadata lives on GitHub, not locally.
- **No coordinator file:** like agent view (Mode 03), the subagents are deliberately disjoint. The *plan* coordinates them upfront (which slice each one owns); after that, they don't communicate. **That's why `/batch` succeeds: each worker can't conflict with another, because the planner already gave them non-overlapping work.**
- **What this means in practice:** if `/batch` ever produces a merge conflict, that's a planner bug — the split wasn't truly disjoint. Worth flagging.

**Files to inspect during the exercise:**
```bash
ls .claude/worktrees/ | grep -i batch
git worktree list
git branch -a | grep -i batch
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -10   # main + N subagents
# If pushed to a remote:
gh pr list --search "batch"
```

See [../ON-DISK.md](../ON-DISK.md) for the cross-mode table — `/batch` is the row with the largest count of artifacts but the simplest coordination mechanism ("the plan").

## Note: PRs vs. local branches
`/batch` is designed to open PRs on a remote. For the lab, two options:

- **(a) Push to a throwaway remote.** Create a private repo on GitHub, push the `app/` repo there, then run `/batch` — you'll see real PRs.
- **(b) Inspect local branches.** Run `/batch` without a remote and use `git branch -a` + `git diff main..<branch>` to inspect the proposed changes. The learning is the same; only the review surface differs.

This recipe is written for option (b) and adds optional PR-flavored notes for option (a).

## Before you start
- [ ] `lab/05-batch/app/` exists and is its own git repo with one "baseline" commit
- [ ] `cd app && git log --oneline` shows one commit, tree is clean
- [ ] Two terminals open in `lab/05-batch/app/` — one for Claude, one for git inspection
- [ ] (Optional) Throwaway GitHub remote configured: `git remote add origin <url>` + `git push -u origin main`
- [ ] [OBSERVATIONS.md](OBSERVATIONS.md) open and empty

## Steps

### Step 1 — Snapshot the starting state
Terminal 2:
```
git log --oneline
git branch -a
git worktree list
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of all three commands (expect: one branch, one worktree, one commit)

### Step 2 — Run /batch with a mechanical change
Terminal 1:
```
claude
```

Then in the Claude session:
```
/batch Add a top-of-file purpose comment (one sentence describing what the file does) to each Rust source file in backend/src/. Also add a JSDoc comment above each exported function in frontend/src/ describing the function in one sentence.
```

**Look at:** before any work starts, `/batch` shows you a **plan** — how many subagents it will spawn and how it splits the work. Read the plan carefully before approving.

**Checkpoint (paste in OBSERVATIONS.md):**
- How many subagents did `/batch` plan to spawn?
- How did it split the work (per-file? per-directory? something else)?
- Did the split look reasonable?

### Step 3 — Approve the plan
Approve the proposed split.

In terminal 2, immediately:
```
git worktree list
git branch -a
ls .claude/worktrees/
```

**Look at:** new worktrees and branches appearing — one per subagent.

**Checkpoint (paste in OBSERVATIONS.md):**
- Number of new worktrees (should match the planned subagent count)
- Number of new branches
- Branch names (paste a few examples)

### Step 3b — On-disk inspection: many worktrees, many transcripts, no coordinator
Right after approval, in terminal 2:
```
ls .claude/worktrees/ | grep -i batch
ls .git/worktrees/
git branch -a | grep -i batch
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -10
```

**Look at:** (a) N worktree directories, (b) N matching git metadata dirs, (c) N matching branch refs, (d) N+1 JSONL transcripts (subagents + main). Also:
```
ls ~/.claude/ | grep -iE "batch|plans"
```

**Look at:** the expected output is **nothing**. The plan is in the main session's transcript, not in a `/batch`-specific file. Each subagent just sees its own assignment via its starting prompt — there's no shared queue.

**Checkpoint (paste in OBSERVATIONS.md):**
- Counts from each command (worktrees / branches / transcripts)
- Output of the `grep -iE "batch|plans"` line (likely empty)
- One sentence: why doesn't `/batch` need a coordinator file at runtime, when agent teams (Mode 04) does?

### Step 4 — Wait for completion, inspect each branch
Once all subagents are done, in terminal 2:
```
git branch -a
git log --oneline --graph --all
```

If you pushed to a remote (option a):
```
gh pr list
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Final branch count
- (Option a) PR count from `gh pr list`

### Step 5 — Pick one branch and read its diff
Pick any branch, say `<branch-name>`:
```
git diff main..<branch-name>
```

**Look at:** the change should be **scoped only to that subagent's slice**. If you see edits outside its assigned files, that's a bug worth noting.

**Checkpoint (paste in OBSERVATIONS.md):**
- Which branch did you inspect?
- Files changed (from `git diff --stat main..<branch>`)
- Were the changes scoped to the assigned slice only? (yes / no — anything unexpected?)

### Step 6 — Merge all branches and confirm no conflicts
```
git checkout main   # or master
for b in $(git branch | grep -v '^[*+]' | grep -i batch); do
  git merge --no-edit "$b"
done
```

(The grep filter depends on what `/batch` names the branches — adjust as needed.)

**Look at:** all merges should succeed with **no conflicts**. That's the proof the split was clean.

**Checkpoint (paste in OBSERVATIONS.md):**
- All merges succeeded without conflict? (yes / no — if no, which conflicted and why?)
- `git log --oneline --graph --all` after merging

### Step 7 — Verify the file-level result
Pick three source files at random and inspect:
```
head -3 backend/src/main.rs
head -3 frontend/src/main.tsx  # or whatever your entry point is
```

Each should now start with a purpose comment / JSDoc.

**Checkpoint (paste in OBSERVATIONS.md):**
- Were the comments added consistently across files? (yes / no, any pattern violations?)
- Were any files **missed** entirely?

### Step 8 — Clean up
```
for b in $(git branch | grep -v '^[*+]' | grep -i batch); do
  git branch -d "$b"
done
for w in $(git worktree list | tail -n +2 | awk '{print $1}'); do
  git worktree remove "$w"
done
git worktree list
git branch -a
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Back to one branch, one worktree? (paste outputs)

## Final reflection (write in OBSERVATIONS.md)

1. What did this mode do that a plain `claude` session couldn't?
2. What part felt like overkill?
3. If this mode didn't fit your task, which of the other four would you reach for next?
4. **Git evidence:** paste the final `git log --oneline --graph --all`. Confirm: N parallel branches merged into main, no conflict commits.
5. **On-disk evidence:** N worktrees + N branches + N+1 transcripts + no coordinator file. Paste the counts from Step 3b. Note: this is the inverse of agent teams (Mode 04) — `/batch` pushes coordination to plan-time so the workers themselves never need to coordinate.

## When /batch is the right choice
- A change describable in one paragraph that applies to N files independently (mass comment addition, codemod-style refactor, dependency bump across services)
- You want N small reviewable PRs instead of one mega-PR
- The units of work are **disjoint** (no two subagents need to edit the same lines)

## When it's the wrong choice
- The change requires judgment per unit (each file needs different decisions) → use Agent view for a smaller N, or a single session for tiny N
- The units overlap heavily — you'll get merge conflicts that defeat the parallelism
- The whole thing is small enough that one session would just do it — `/batch` planning has overhead

## Token cost notes
- `/batch` planning is cheap; the execution is N parallel sessions. Cost scales with the split size.
- Worth it when the alternative is *you* manually fanning out and reviewing — the human attention savings dominate.

## Compared to its neighbors in this lab
- **vs. Agent view (03):** agent view is for *N different* tasks you wrote individually. `/batch` is for *one* task that splits into N similar pieces automatically.
- **vs. Worktrees (02):** `/batch` is the highest-level user of worktrees in this lab. Every subagent gets one. You're seeing the same primitive at scale.
- **vs. Agent teams (04):** teams add coordination between members. `/batch` subagents are deliberately disjoint — that's why they don't conflict.

## Reference
- [../../README.md](../../README.md) /batch row
- [../../plan.md](../../plan.md) Exercise 6
- Docs: https://code.claude.com/docs/en/commands
