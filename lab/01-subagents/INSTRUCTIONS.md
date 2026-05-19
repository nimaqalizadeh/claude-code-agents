# Mode 01 — Subagents

## In one line
Delegated workers inside one session that do a side task in their own context and return a summary — your main conversation stays small.

## Under the hood — what Claude actually stores on disk

A subagent isn't a magic process — it's a file. When you create `api-tester` via `/agents`, Claude writes a Markdown file with YAML frontmatter and reads it back whenever the subagent is invoked.

- **Path (user scope):** `~/.claude/agents/<name>.md` — created by `/agents` when you save a Personal agent.
- **Path (project scope):** `<repo>/.claude/agents/<name>.md` — checked in alongside the code if defined for a project.
- **Format:** Markdown body (the subagent's system prompt) preceded by YAML frontmatter.
- **Schema (key frontmatter fields):**
  - `name` — used in the prompt when you say "use the api-tester subagent"
  - `description` — shown in `/agents` and used by the model to decide when to delegate
  - `tools` — comma-separated list of tools the subagent is *allowed* to call. Anything not listed is unavailable to it.
  - `model` — `haiku`, `sonnet`, `opus`, or `inherit`
- **Lifecycle:** created on `/agents` save, never auto-mutated, deleted via `/agents` UI or `rm`. Surviving a session restart is automatic — it's just a file.
- **How invocation works:** the main session spawns a fresh conversation with this file's body as the system prompt and only the listed tools enabled. The main session sees a single *delegating* indicator + the subagent's final summary. **None of the subagent's intermediate tool calls or read content pollutes the main session's context** — that's the whole point of the mode.
- **Main session transcript:** `~/.claude/projects/<encoded-cwd>/*.jsonl` — one JSONL per conversation. The subagent's transcript is a *separate* JSONL. Context isolation is filesystem-level: two files, two conversations.

**Files to inspect during the exercise:**
```bash
ls ~/.claude/agents/
cat ~/.claude/agents/api-tester.md            # the subagent itself
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl  # one JSONL per conversation
```

See [../ON-DISK.md](../ON-DISK.md) for the same info in the cross-mode table.

## Before you start
- [ ] `lab/01-subagents/app/` exists and is its own git repo with one "baseline" commit (run the fan-out script from [../00-baseline/INSTRUCTIONS.md](../00-baseline/INSTRUCTIONS.md) Step 6)
- [ ] `cd app && git log --oneline` shows exactly one commit, tree is clean
- [ ] Backend running (`cd backend && cargo run`) — required for Step 4's API tests
- [ ] [OBSERVATIONS.md](OBSERVATIONS.md) open and empty

## Steps

### Step 1 — Open a plain session and snapshot the starting state
```
cd lab/01-subagents/app
git log --oneline
git status
claude
```

**Look at:** the top-right context % in the Claude UI; the starting commit hash from `git log`.

**Inspect with git:** `git log --oneline` should show one commit. `git status` should be clean.

**Checkpoint (paste in OBSERVATIONS.md):**
- Starting commit hash
- Starting context %
- `git status` output (expect: clean)

### Step 2 — Use the built-in Explore subagent for a read-only audit
Prompt:
```
Use the Explore subagent to find every place a malicious user could break this app —
backend and frontend. Return a short numbered list. Do not paste code back.
```

**Look at:** the "delegating to Explore" indicator. Notice that you don't see the file reads scroll through your main session — they happen in the subagent's context.

**Inspect with git** (in another terminal):
```
git status
git log --oneline
```

**Checkpoint (paste in OBSERVATIONS.md):**
- `git status` output (expect: still clean — Explore is read-only)
- `git log --oneline` (expect: still one commit)
- Did the context % move much? By how much?
- How many items in the returned list?

### Step 3 — Create a custom Haiku-only `api-tester` subagent
Type `/agents` → **Personal** → **Create new agent**.

Fill in:
- **Name:** `api-tester`
- **Description:** *"Tests the todo API by hitting endpoints with curl and reports any unexpected behavior. Read-only — must not modify code."*
- **Model:** Haiku
- **Tools:** deselect all, then select **only** Bash, Read, Grep, Glob

Save.

**Look at:** the tools checklist before you save. Write and Edit should be unchecked.

**Checkpoint (paste in OBSERVATIONS.md):**
- Which tools are enabled for `api-tester`?
- Why is Haiku the right model for this subagent? (one sentence)

### Step 3b — Inspect the subagent file on disk
The agent you just saved is now a file. Look at it:
```
ls ~/.claude/agents/
cat ~/.claude/agents/api-tester.md
```

**Look at:** the YAML frontmatter. The `tools:` line should list **only** Bash, Read, Grep, Glob (the four you checked) — no Write, no Edit. The `model:` field says `haiku`. The body is whatever description / system prompt `/agents` generated.

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of `cat ~/.claude/agents/api-tester.md` (the whole file — it's short)
- Confirm: `tools:` lists only the four you selected? Write/Edit absent?
- Realize: this file *is* the subagent. The tool restriction is not enforced by some hidden mechanism — it's right there in plain text.

### Step 4 — Run the api-tester subagent against the live backend
Make sure `cargo run` is running in the backend dir. Then in your Claude session:

```
Use the api-tester subagent to verify GET /todos, POST /todos, and DELETE /todos/:id
behave correctly, including edge cases: empty titles, missing IDs, malformed JSON.
```

**Look at:** the subagent runs curl commands you don't have to read. Your main session shows the summary, not the curl output.

**Inspect with git:**
```
git status
git log --oneline
```

**Checkpoint (paste in OBSERVATIONS.md):**
- `git status` output (expect: clean — tool restrictions block writes)
- `git log --oneline` (expect: still one commit)
- The summary the subagent returned (paraphrase in 2-3 lines)

### Step 4b — Inspect transcripts: main session vs. subagent
Each conversation Claude Code runs is a separate JSONL file. The subagent's intermediate work — every curl command it ran, every file it read — lives in *its* JSONL, not yours.

```
ENCODED=$(pwd | sed 's|/|-|g')
ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -5
```

**Look at:** multiple JSONL files. The newest one(s) include the subagent run. Pick a recent one and peek at its size:
```
wc -l ~/.claude/projects/*$ENCODED*/*.jsonl
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Output of `ls -lt` (multiple JSONLs present?)
- Line counts from `wc -l` — which JSONLs are biggest? The subagent's transcript should be heftier than your main session's, because *all* the curl output went there, not to your main context.

This is the on-disk explanation for why subagents save tokens: the verbose intermediate work is in a sibling file, not in your main conversation.

### Step 5 — Try to make the subagent write code (proving the restriction)
Prompt:
```
api-tester: add a try/catch around the POST handler in backend/src/main.rs.
```

**Look at:** the subagent should refuse, error, or report it can't — because Write and Edit aren't in its tool list.

**Inspect with git:**
```
git status
git diff
git log --oneline
```

**Checkpoint (paste in OBSERVATIONS.md):**
- What happened when you asked the read-only subagent to write?
- `git status` and `git diff` output (expect: clean, empty)
- This is the proof that **tool restrictions are real, not advisory**.

## Final reflection (write in OBSERVATIONS.md)

1. What did this mode do that a plain `claude` session couldn't?
2. What part felt like overkill?
3. If this mode didn't fit your task, which of the other four would you reach for next?
4. **Git evidence:** paste the final `git log --oneline --graph --all` and `git branch -a`.
5. **On-disk evidence:** paste `cat ~/.claude/agents/api-tester.md` and the line counts of the JSONL transcripts. Point at the field/file that made the mode's behavior click for you.

## When subagents are the right choice
- Side task that would flood your main context (search, audit, log analysis, doc reading)
- You want a strict capability boundary (read-only, no network, etc.) on a piece of work
- The result you want back is a *summary*, not a stream of intermediate output

## When they're the wrong choice
- The task needs interactive back-and-forth turn-by-turn — that's a regular session, not a subagent
- The work is large enough to be its own job → consider Agent view instead
- You need *isolated edits* to overlapping files → that's worktrees, not subagents

## Token cost notes
- Pick **Haiku** for any subagent doing exploration or curl-style verification. Sonnet/Opus is wasted on these.
- Each subagent invocation is roughly the cost of *its own* context window — not your main session's. That's why this mode is cheap: the expensive long context stays small.

## Compared to its neighbors in this lab
- **vs. plain baseline (00):** baseline read everything into your main context; this mode quarantines the side task.
- **vs. Worktrees (02):** worktrees isolate *files*, subagents isolate *context*. Often used together.
- **vs. Agent view (03):** agent view spawns full background *sessions*; subagents are workers *inside* one session.

## Reference
- [../../README.md](../../README.md) Subagents row
- [../../plan.md](../../plan.md) Exercise 2
- Docs: https://code.claude.com/docs/en/sub-agents
