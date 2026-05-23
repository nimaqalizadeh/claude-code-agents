# Step 0 — Build the baseline (plain Claude Code)

This is the warm-up. You're running plain `claude` with no flags — no subagents, no worktrees, no agent view. The point is to feel the *default* experience so the five modes have something to compare against.

## In one line
A single interactive session does the whole task in one place, in one git history.

## Before you start
- [ ] You are in `lab/00-baseline/` (an empty directory at this point)
- [ ] `cargo`, `node`, and `npm` are installed
- [ ] Two free terminals (one for backend, one for frontend) when the build finishes

## Steps

### Step 1 — Open a plain Claude Code session
```
cd lab/00-baseline
claude
```

**Checkpoint:** record in OBSERVATIONS.md — starting context %, what subagents are visible if you type `/agents`.

### Step 2 — Paste the build prompt

> **One prompt, one Claude session.** Paste the whole block below into the single `claude` session you opened in Step 1. Claude will create both `backend/` and `frontend/` from it. Do **not** open a second `claude` session for the frontend — that's not what this mode is about. (The two terminals appear later, in Step 3, only to *run* the two services side by side after Claude has built them.)

```
Create a minimal todo app.

Backend in `backend/`: Rust with axum, in-memory storage (Mutex<Vec<Todo>>),
endpoints GET /todos, POST /todos {title}, DELETE /todos/:id.
Enable CORS for localhost:5173.

Frontend in `frontend/`: Vite + React + TypeScript, one App component that
lists todos, has an input to add one, and a delete button per item.

Keep both as small as possible.
```

**Look at:** how many files Claude reads/writes, how many tool calls scroll past, what your context % is by the time it finishes.

**Checkpoint:** paste in OBSERVATIONS.md — file count created, end-of-session context %.

### Step 3 — Verify both halves run

> Open **two new shell terminals** (separate from your Claude session — you can leave Claude open in its own terminal). The two commands below are long-running dev servers; they each need their own terminal.

Terminal A (new shell, in `lab/00-baseline/`):
```
cd backend && cargo run
```

Terminal B (another new shell, in `lab/00-baseline/`):
```
cd frontend && npm install && npm run dev
```

Open `http://localhost:5173`. Add a todo. Delete it.

**Checkpoint:** in OBSERVATIONS.md — did it work first try? If not, how many follow-up prompts did it take to fix?

### Step 4 — Initialize git and commit

First write a `.gitignore` so build artifacts (`target/`, `node_modules/`) don't get committed:
```
cat > .gitignore <<'EOF'
# Rust
target/

# Node
node_modules/
dist/

# macOS
.DS_Store
EOF
```

Then init + commit:
```
git init
git add -A
git status        # sanity check: no target/, no node_modules/
git commit -m "baseline todo app"
git log --oneline
```

**Checkpoint:** paste the `git log --oneline` output (one line) in OBSERVATIONS.md. This commit hash is the **starting state** every mode dir will inherit.

> The `.gitignore` rides along when Step 6 copies this dir into the five mode dirs, so each of `lab/0N-*/app/` inherits it automatically — no need to recreate it five times.

### Step 4b — Locate your Claude session transcript on disk
Now that you've completed a real plain-`claude` build, your conversation has been persisted. Find it:
```
ENCODED=$(pwd | sed 's|/|-|g')
ls ~/.claude/projects/ | grep "$ENCODED"
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -3
```

Open one of those JSONL files and read the first line:
```
head -1 ~/.claude/projects/*$ENCODED*/<one-of-them>.jsonl | jq . 2>/dev/null | head -40
```

**Look at:** the JSONL is the session — each line is a message or tool call. This is *the* artifact you'll find every Claude Code mode using. Every subagent, every agent-view row, every `/batch` worker writes its own JSONL here.

**Checkpoint (paste in OBSERVATIONS.md):**
- The encoded-cwd directory name (paste it — confirms the slashes-to-dashes convention)
- Output of `ls -lt` showing newest JSONLs (should include your build session)
- A 10-15 line excerpt from the JSONL (first message or two) — just so you've laid eyes on the format
- **The `sessionId` field from any line** + the JSONL's **filename** (without `.jsonl`). They should be the same UUID. *The filename is the session id.* That's how Claude Code finds and resumes conversations — and how subagents/worktrees/agent-view rows each get their own file: they're given their own session id.

This file location is referenced by [../ON-DISK.md](../ON-DISK.md) for every mode that follows.

### Step 5 — Write HOW-TO-RUN.md
A 5-line file with the two commands above, so future you doesn't have to remember. Have Claude write it:
```
Write HOW-TO-RUN.md at the project root with the commands to run backend and frontend, including which ports each uses.
```

Commit:
```
git add HOW-TO-RUN.md && git commit -m "add HOW-TO-RUN"
```

**Checkpoint:** `git log --oneline` now shows two commits.

### Step 6 — Fan the baseline out to the five mode dirs
Back at `claude-code-agents/`:
```
cd ../..
for d in 01-subagents 02-worktrees 03-agent-view 04-agent-teams 05-batch; do
  cp -R lab/00-baseline lab/$d/app
  rm -rf lab/$d/app/.git
  (cd lab/$d/app && git init && git add -A && git commit -m "baseline (from 00-baseline)")
done
```

**Checkpoint:** verify each `lab/0N-*/app/` is an independent git repo with one commit:
```
for d in 01-subagents 02-worktrees 03-agent-view 04-agent-teams 05-batch; do
  echo "=== $d ==="
  git -C lab/$d/app log --oneline
done
```
Paste this in OBSERVATIONS.md — five identical-looking outputs, one commit each.

## Final reflection (write in OBSERVATIONS.md)
1. How much of your main-session context did the build burn? (Compare to what you'd expect Mode 01 to burn for a similar-scope task.)
2. What's the simplest task that would push you to reach for one of the five modes instead of plain `claude`?
3. **Git evidence:** paste final `git log --oneline` from `lab/00-baseline/` and from one of the copied `lab/0N-*/app/` repos.

## Reference
- [plan.md](../../plan.md) Exercise 1 (the original baseline recipe)
- README.md row: none — this is the *absence* of mode, the control group.
