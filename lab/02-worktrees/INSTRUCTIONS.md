# Mode 02 — Worktrees

## In one line
Separate git checkouts so parallel sessions never touch each other's files — the file-isolation primitive everything else builds on.

## Under the hood — what Claude actually stores on disk

Worktrees aren't a Claude Code invention — they're standard `git`. `claude --worktree <name>` is shorthand for "run `git worktree add`, `cd` into the new directory, start a new session there." No Claude-specific state file involved; just git's own bookkeeping.

- **Working tree:** `<repo>/.claude/worktrees/<name>/` — a full filesystem checkout. Real files. Edits here don't appear in the main checkout until you merge.
- **Git metadata:** `<repo>/.git/worktrees/<name>/` — git's per-worktree state. Contains:
  - `HEAD` — a single-line file with the branch ref this worktree points at (e.g. `ref: refs/heads/mark-done`)
  - `commondir` — a single-line file with the path back to the main `.git` directory. *This* is why worktrees can share the objects database but isolate the working files.
  - `gitdir` — a single-line file pointing back to the working tree.
- **Branch ref:** `<repo>/.git/refs/heads/<name>` — same format as any branch.
- **Format:** plain text files, one value per file. No JSON. Standard git.
- **Lifecycle:**
  - **Create:** `git worktree add` (which `claude --worktree` runs for you). Allocates both the working tree dir and the `.git/worktrees/<name>/` metadata dir.
  - **Mutate:** as you work, only the worktree's own `HEAD` and index change. The main checkout's `HEAD` is untouched.
  - **Remove:** `git worktree remove` deletes both the working tree and the metadata. The branch ref persists until `git branch -d`.
- **How isolation works:** each worktree has its own `HEAD`, its own index, its own working files. The objects database (`.git/objects/`) is shared via `commondir`. No locking, no IPC — git just keeps separate refs.

**Files to inspect during the exercise:**
```bash
git worktree list                          # canonical listing
ls .claude/worktrees/                      # the working trees
ls .git/worktrees/                         # the metadata dirs
cat .git/worktrees/mark-done/HEAD          # ref this worktree points at
cat .git/worktrees/mark-done/commondir     # path back to main .git
```

See [../ON-DISK.md](../ON-DISK.md) for the cross-mode table.

## Before you start
- [ ] `lab/02-worktrees/app/` exists and is its own git repo with one "baseline" commit
- [ ] `cd app && git log --oneline` shows one commit, tree is clean
- [ ] **Three** terminals open in `lab/02-worktrees/app/` — call them A, B, C (C is your git-inspector)
- [ ] [OBSERVATIONS.md](OBSERVATIONS.md) open and empty

## Steps

### Step 1 — Snapshot the starting state
In terminal C:
```
git log --oneline --graph --all
git worktree list
git branch -a
```

**Look at:** there's one branch (`main` or `master`), one worktree (the current directory), one commit.

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of all three commands above

### Step 2 — Start the `mark-done` feature in its own worktree
In terminal A:
```
claude --worktree mark-done
```

Prompt:
```
Add a "mark as done" feature.
- Backend: new endpoint PATCH /todos/:id that toggles a `done: bool` field on the Todo struct.
- Frontend: a checkbox per todo that calls PATCH and crosses out the title when done.
```

In terminal C (while A is still working):
```
git worktree list
git branch -a
ls .claude/worktrees/
```

**Look at:** a new directory under `.claude/worktrees/` named something like `mark-done`. A new branch with the same name in `git branch -a`. The worktree list now has two entries.

**Checkpoint (paste in OBSERVATIONS.md):**
- Worktree path that appeared
- Branch name that appeared
- Output of `git worktree list` (expect: two entries)

### Step 2b — Inspect the worktree's git metadata on disk
Now that `mark-done` has been created, look at what git wrote. In terminal C:
```
ls .git/worktrees/
ls .git/worktrees/mark-done/
cat .git/worktrees/mark-done/HEAD
cat .git/worktrees/mark-done/commondir
cat .git/worktrees/mark-done/gitdir
```

**Look at:** three tiny single-line files. `HEAD` shows which branch this worktree is on. `commondir` is the relative path back to the main `.git`. `gitdir` is the absolute path to the worktree's working directory. **This is the entire isolation mechanism** — git uses `commondir` to find the shared objects database, but `HEAD` and the index are local to this worktree.

**Checkpoint (paste in OBSERVATIONS.md):**
- `ls .git/worktrees/mark-done/` output
- Contents of `HEAD`, `commondir`, `gitdir` (one line each)
- One-sentence explanation: why does this layout let two sessions edit `App.tsx` without conflict?

### Step 3 — Start the `todo-count` feature in a second worktree
In terminal B (separate window, while A still running):
```
claude --worktree todo-count
```

Prompt:
```
Add a footer to the frontend showing "N todos remaining" — count the items where done is false.
No backend changes needed.
```

In terminal C:
```
git worktree list
git branch -a
```

**Look at:** now three worktrees, three branches. **The two Claude sessions cannot see each other's edits.**

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of `git worktree list` (expect: three entries)
- Output of `git branch -a` (expect: three branches)

### Step 4 — Compare the in-flight diffs (the key observation)
While both sessions are still running, in terminal C:
```
# Adjust paths to match what `git worktree list` shows
WT_A=.claude/worktrees/mark-done
WT_B=.claude/worktrees/todo-count

git -C $WT_A diff
git -C $WT_B diff
```

**Look at:** do they both touch `frontend/src/App.tsx`? If yes — *this is the whole point of worktrees*. Without them, the two sessions would have raced on the same file.

**Checkpoint (paste in OBSERVATIONS.md):**
- Files modified in worktree A
- Files modified in worktree B
- Did they both touch `App.tsx`? (yes / no)
- If yes: which lines did each one touch?

### Step 5 — Both sessions finish; merge in order
Wait for both Claude sessions to finish their commits. Then in terminal C:
```
git checkout main  # or master, whichever you have
git merge mark-done
git merge todo-count
```

**Look at:** the second merge may have a conflict in `App.tsx`. If it does:
```
git status                # tells you which file
git diff                  # shows you the conflict markers
# edit App.tsx to resolve, then:
git add frontend/src/App.tsx
git commit
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Did `git merge todo-count` conflict? (yes / no)
- If yes: which file, which lines, how did you resolve?

### Step 6 — Verify the merged result
```
git log --oneline --graph --all
```

Run the app:
```
cd backend && cargo run    # terminal A (kill the Claude session first)
cd frontend && npm run dev # terminal B
```

Open `http://localhost:5173` and confirm both features work: checkbox toggles, footer counts remaining.

**Checkpoint (paste in OBSERVATIONS.md):**
- `git log --oneline --graph --all` output (paste — should show two branches merged into main)
- Both features work? (yes / no, what's broken if no)

### Step 7 — Clean up the worktrees
```
git worktree remove .claude/worktrees/mark-done
git worktree remove .claude/worktrees/todo-count
git worktree list
git branch -d mark-done todo-count   # optional: delete merged branches
```

**Checkpoint (paste in OBSERVATIONS.md):**
- `git worktree list` output (expect: back to one entry)
- `git branch -a` output

## Final reflection (write in OBSERVATIONS.md)

1. What did this mode do that a plain `claude` session couldn't?
2. What part felt like overkill?
3. If this mode didn't fit your task, which of the other four would you reach for next?
4. **Git evidence:** paste the final `git log --oneline --graph --all` and `git branch -a`. In prose, identify which lines came from agent A vs. agent B vs. your merge commits.
5. **On-disk evidence:** paste the contents of one `.git/worktrees/<n>/HEAD` + `commondir` from before cleanup. Note which field made the isolation mechanism click for you.

## When worktrees are the right choice
- Two or more sessions touching overlapping files
- You want to keep the parent branch clean while N feature attempts run in parallel
- Any other mode that *also* parallelizes work (agent view, /batch) — worktrees are doing the file isolation under the hood

## When they're the wrong choice
- A single sequential session would do — worktree ceremony isn't free
- The work doesn't actually parallelize (each step depends on the previous one's output)

## Token cost notes
- Each worktree session is a full Claude session — cost is roughly *2× plain* for two parallel features. The savings come from wall-clock time, not tokens.

## Compared to its neighbors in this lab
- **vs. Subagents (01):** subagents isolate context, worktrees isolate files. Different problems.
- **vs. Agent view (03):** agent view *uses* worktrees automatically; this exercise teaches you what's happening underneath.
- **vs. /batch (05):** /batch spawns 5–30 worktrees from one instruction; here you create two by hand and feel each one.

## Reference
- [../../README.md](../../README.md) Worktrees row
- [../../plan.md](../../plan.md) Exercise 3
- Docs: https://code.claude.com/docs/en/worktrees
