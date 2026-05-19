# On-disk reference — what each mode stores, and where

Quick-reference card. Fill in `(verified)` against any row after you've `cat`'d the file yourself during the corresponding exercise. If your Claude Code version stores something elsewhere, write the path you actually found.

> Inspired by [alexop.dev — *From Tasks to Swarms: Agent Teams in Claude Code*](https://alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code/), which is the canonical source for the agent-teams row.

## Cross-mode table

| Mode | Primary paths | Format | Coordination mechanism | What survives after cleanup |
|------|---------------|--------|------------------------|------------------------------|
| **Subagents** | `~/.claude/agents/<name>.md` (user) or `<repo>/.claude/agents/<name>.md` (project) + per-conversation transcripts in `~/.claude/projects/<encoded-cwd>/*.jsonl` | Markdown + YAML frontmatter (`name`, `description`, `tools`, `model`) | none — sequential delegation from the parent | the agent `.md` file (until you `rm` or delete via `/agents`) |
| **Worktrees** | `<repo>/.claude/worktrees/<name>/` (working tree) + `<repo>/.git/worktrees/<name>/` (git metadata: `HEAD`, `commondir`, `gitdir`) | git refs + a working directory | none — file isolation via standard git worktree | the branch ref (until `git branch -d`) |
| **Agent view** | One worktree per row under `.claude/worktrees/<auto-id>/` + one JSONL transcript per row in `~/.claude/projects/<encoded-cwd>/` | same as worktrees + JSONL | none — rows are independent (no shared task list, no messaging) | branches + session transcripts |
| **Agent teams** | `~/.claude/teams/<team>/config.json` + `~/.claude/tasks/<team>/<id>.json` | JSON: `config.json` has `members[]{name,agentId,agentType}`; each task has `id`, `subject`, `description`, `status` (`pending`/`in_progress`/`completed`), `owner` | task files act as a queue + lock (claim by writing `owner`); `SendMessage()` for direct teammate-to-teammate messages | team config + task files until removed |
| **/batch** | N worktrees under `.claude/worktrees/<batch-…>/` + N branches in `.git/refs/heads/` + N JSONL transcripts in `~/.claude/projects/<encoded-cwd>/` (+ PRs on remote if pushed) | same as worktrees + JSONL + GitHub PR metadata | the upfront plan (disjoint slices) — no runtime coordination between subagents | branches + PRs |

## How coordination really works

Reading down the "Coordination mechanism" column reveals three patterns:

1. **No coordination** (Subagents, Worktrees, Agent view, /batch) — the work is structurally independent. Either there's only one worker active at a time (Subagents), or workers are isolated by design (Worktrees, Agent view, /batch).
2. **File-based coordination** (Agent teams) — task JSON files are the queue *and* the lock. A teammate writes its name to `owner` to claim work. Other teammates polling `TaskList()` see the owner and skip.
3. **Pre-coordination** (/batch's planning phase) — the plan upfront defines disjoint slices, so the *workers themselves* don't need to coordinate during execution.

Knowing which row you're in tells you what can go wrong: file-based coordination has race conditions (mitigated by atomic writes); pre-coordination fails when the slices weren't actually disjoint (merge conflicts at the end).

## Encoded-cwd convention

Claude Code stores per-project sessions under `~/.claude/projects/<encoded-cwd>/`, where `<encoded-cwd>` is the absolute path with `/` replaced by `-`. For example:

```
/Users/darya/Desktop/github/claude-code-agents/lab/01-subagents/app
→ -Users-darya-Desktop-github-claude-code-agents-lab-01-subagents-app
```

Find your project's dir with:
```bash
ENCODED=$(pwd | sed 's|/|-|g')
ls ~/.claude/projects/ | grep "$ENCODED"
```

(The leading dash may or may not be present depending on your CC version — `grep` makes that not matter.)

## What changes between modes

A useful pattern: **what does each new mode add over the previous one in the cheap→expensive ordering?**

- Plain `claude` → **Subagents:** adds context isolation via separate transcripts.
- Subagents → **Worktrees:** adds file isolation via git worktrees (the agents themselves are unchanged; what's new is the filesystem layout).
- Worktrees → **Agent view:** adds a UI for managing N worktree-based sessions in parallel without N terminals.
- Agent view → **Agent teams:** adds inter-agent coordination via the `tasks/` JSON files + `SendMessage()` IPC. *This* is the qualitative jump.
- Agent teams → **/batch:** trades the runtime coordination of teams for upfront planning — workers stay independent (back to /batch's pre-coordination model).

## When you don't see what this doc predicts

If a path is missing or different on your machine:

1. **Record what you actually found** in OBSERVATIONS.md (and ideally update this table with a `(verified: <actual path>)` note).
2. CC's internal storage paths can change between versions — your finding is more authoritative than this doc.
3. Use `ls -la ~/.claude/` and `find ~/.claude -maxdepth 3 -type d` to map your install.

The discrepancy itself is data: it tells you the *contract* (what state CC needs to persist) is stable even when the *paths* aren't.
