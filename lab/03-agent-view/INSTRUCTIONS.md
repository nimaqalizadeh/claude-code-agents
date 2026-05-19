# Mode 03 — Agent view

## In one line
One screen to dispatch and monitor several background sessions — you hand off tasks, check status at a glance, and step in only when one needs you.

## Under the hood — what Claude actually stores on disk

Agent view is a UI layer on top of two primitives you've already seen: **worktrees** (Mode 02) and **session transcripts** (Mode 00). Each row in the UI is one of each. There is no central coordinator file; the rows are independent by design — that's what distinguishes agent view from agent teams (Mode 04).

- **Per-row worktree:** `<repo>/.claude/worktrees/<auto-id>/` — Claude generates the id when you dispatch the prompt. Standard git worktree under the hood, with matching `.git/worktrees/<auto-id>/` metadata.
- **Per-row branch:** `<repo>/.git/refs/heads/<auto-id>` — same `auto-id` as the worktree.
- **Per-row session transcript:** `~/.claude/projects/<encoded-cwd>/*.jsonl` — one JSONL per row, in addition to the agent-view UI's own session.
- **Row state (running / yellow / green):** *not* persisted as a state file. The indicators come from whether the underlying Claude process is currently working (running), awaiting input (yellow), or has finished its turn (green). When you close `claude agents`, the rows' sessions either persist or terminate depending on the implementation — the transcripts remain on disk either way.
- **What's missing — and why it matters:** no `~/.claude/agent-views/<id>/tasks.json` or anything similar. Rows don't share state with each other. There is no message bus between them, no shared queue. **If row A needs the output of row B, agent view cannot deliver it — that's agent teams' job.**

**Files to inspect during the exercise:**
```bash
ls .claude/worktrees/                                                  # one dir per row
git worktree list                                                      # same info via git
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -10                # newest JSONLs include one per row
# Optional: confirm no shared coordinator file exists
ls ~/.claude/ | grep -iE "agent-view|rows|sessions"                    # expect: nothing (or just a config file)
```

See [../ON-DISK.md](../ON-DISK.md) for the cross-mode table — note how agent view's coordination column reads "none (rows are independent)."

## Before you start
- [ ] `lab/03-agent-view/app/` exists and is its own git repo with one "baseline" commit
- [ ] `cd app && git log --oneline` shows one commit, tree is clean
- [ ] **Two** terminals open in `lab/03-agent-view/app/` — one for `claude agents`, one for git inspection
- [ ] [OBSERVATIONS.md](OBSERVATIONS.md) open and empty

## Steps

### Step 1 — Snapshot the starting state
Terminal 2:
```
git log --oneline --graph --all
git worktree list
git branch -a
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of all three commands (expect: one branch, one worktree, one commit)

### Step 2 — Open the agent view
Terminal 1:
```
claude agents
```

**Look at:** the multi-row UI. There should be a prompt field to dispatch new sessions and an empty list of rows.

**Checkpoint (paste in OBSERVATIONS.md):**
- A short description of what you see on screen (icons, layout, anything that looks different from a normal `claude` session)

### Step 3 — Dispatch three independent jobs
Type each prompt, hit Enter to dispatch, **don't wait** between them:

Prompt 1:
```
Write a README.md at the project root explaining how to run backend and frontend, including which ports each uses.
```

Prompt 2:
```
Add basic input validation to the backend POST /todos endpoint: reject empty titles with HTTP 400 and an error message.
```

Prompt 3:
```
Add a confirmation dialog to the frontend delete button using window.confirm() before calling DELETE.
```

**Look at:** three rows in the UI, each with an animated indicator. None should be blocked yet.

In terminal 2 (while all three are running):
```
git worktree list
git branch -a
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of both commands (expect: three new worktrees, three new branches)
- Names of the three new branches

### Step 3b — Inspect what each row created on disk
Open a separate terminal in the same `lab/03-agent-view/app/` directory:
```
ls .claude/worktrees/
git worktree list
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -10
```

**Look at:** N worktree dirs (one per row), N+1 JSONL files (one per row + the agent-view UI's own session). Also try:
```
ls ~/.claude/ | grep -iE "agent-view|rows|sessions"
```

**Look at:** the expected output is **nothing** (or just a config-style file). There's no shared `tasks.json` or `rows.json`. That absence is the point — rows don't coordinate.

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of `git worktree list` (N+1 entries: main + N rows)
- Output of `ls -lt ~/.claude/projects/...` (multiple JSONLs)
- Output of the `grep -iE` line (likely empty)
- One sentence: how does the absence of a coordinator file shape what agent view can and can't do?

### Step 4 — Navigate the agent view without attaching
Use:
- `↑`/`↓` to move between rows
- `Space` to peek at a row (read its current output without attaching)
- `←` to leave peek mode

**Look at:** which row turns yellow first? Yellow = needs your input. Which goes green first? Green = done.

**Checkpoint (paste in OBSERVATIONS.md):**
- Which job turned yellow first? Why did it need input?
- Which job went green first?

### Step 5 — Attach to one that needs you
Move to a yellow row, press `Enter` to attach. Answer whatever it's asking. `←` to detach.

**Look at:** while you were attached, the other two rows kept working — you can see their indicators still moving.

**Checkpoint (paste in OBSERVATIONS.md):**
- What was the yellow row stuck on?
- Confirm: were the other two rows still progressing while you were attached?

### Step 6 — Wait for all green, then inspect
Once all three rows are green, in terminal 2:
```
git branch -a
git log --oneline --graph --all
```

**Look at:** three feature branches, each with at least one commit, none of them merged yet.

**Checkpoint (paste in OBSERVATIONS.md):**
- `git branch -a` output
- `git log --oneline --graph --all` output

### Step 7 — Merge all three into main
```
git checkout main   # or master
git merge <branch-1>
git merge <branch-2>
git merge <branch-3>
```

If any conflict: `git status` to find the file, edit to resolve, `git add` + `git commit`.

**Checkpoint (paste in OBSERVATIONS.md):**
- Any conflicts? Which one(s)? How resolved?
- Final `git log --oneline --graph --all` after merges

### Step 8 — Verify and clean up
Run the app:
```
cd backend && cargo run     # terminal 1
cd frontend && npm run dev  # terminal 2
```

Confirm: there's a `README.md`, POST with empty title returns 400, delete shows a confirm dialog.

Then clean up:
```
# back at the app/ root, kill the dev servers first
for w in $(git worktree list | tail -n +2 | awk '{print $1}'); do
  git worktree remove "$w"
done
git worktree list
```

**Checkpoint (paste in OBSERVATIONS.md):**
- All three changes present in the app? (yes / no, what's missing if no)
- `git worktree list` output (expect: back to one entry)

## Final reflection (write in OBSERVATIONS.md)

1. What did this mode do that a plain `claude` session couldn't?
2. What part felt like overkill?
3. If this mode didn't fit your task, which of the other four would you reach for next?
4. **Git evidence:** paste the final `git log --oneline --graph --all` and `git branch -a`. In prose, identify which commits came from each of the three agents.
5. **On-disk evidence:** paste the `git worktree list` output captured *during* the run (when all 3 rows were active). The fact that you saw N+1 worktrees and N+1 transcripts but no shared coordinator file *is* the explanation for what agent view can and can't do.

## When agent view is the right choice
- You have several independent tasks (no task depends on another's output)
- Each task is small enough that you don't want to babysit it turn-by-turn
- You're okay with the work running in the background while you do other things — yellow = "come help"

## When it's the wrong choice
- Tasks depend on each other → run them sequentially in a single session
- Any task is large enough that you'd want to steer it constantly → that's a foreground session
- Just one task → no benefit over plain `claude`

## Token cost notes
- Each row in the agent view is a full background Claude session — costs N× plain for N rows.
- Savings come from wall-clock time and the *attention savings* of not having to context-switch yourself between tasks.

## Compared to its neighbors in this lab
- **vs. Worktrees (02):** agent view uses worktrees under the hood automatically. You're seeing the higher-level UI on top of what you built by hand in mode 02.
- **vs. Subagents (01):** subagents are workers *inside* one session. Agent view spawns full sessions in parallel.
- **vs. Agent teams (04):** agent view rows don't talk to each other. Teams add inter-agent messaging and a shared task list.

## Reference
- [../../README.md](../../README.md) Agent view row
- [../../plan.md](../../plan.md) Exercise 4
- Docs: https://code.claude.com/docs/en/agent-view
