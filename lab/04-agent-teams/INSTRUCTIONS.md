# Mode 04 — Agent teams (cheap-shape proxy)

## In one line
Multiple coordinated sessions with a shared task list and inter-agent messaging — *or*, in this lab, a parallel-subagent proxy that gives you the **competing-hypotheses → synthesis** feel for a fraction of the cost.

## Why a proxy?
Real agent teams are **experimental and disabled by default** in Claude Code. They're also expensive — every teammate is a full session. For learning purposes, we use three parallel subagents that argue and then synthesize. You get the *shape* of "multiple perspectives + a synthesizer" without the experimental UI or the bill.

A sidebar at the end of this file describes **what the real thing adds** that this proxy doesn't simulate.

## Under the hood — what Claude actually stores on disk

*This is the canonical mode for the "on-disk" pattern in this lab.* The schemas below are taken from [alexop.dev's *From Tasks to Swarms: Agent Teams in Claude Code*](https://alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code/) — read that post for the deep dive. The recipe below mirrors the same depth so you can `cat` the same files yourself if you enable the feature.

### Two directories that define a team

**1. Team config** — `~/.claude/teams/<team-name>/config.json`
- Created when you set up a team.
- Lists the team's members.
- Schema (key fields):
  ```json
  {
    "members": [
      { "name": "qa-pages", "agentId": "abc-123", "agentType": "general-purpose" }
    ]
  }
  ```
- `agentType` selects which subagent definition (from `~/.claude/agents/...md`, Mode 01) the teammate runs as. So a team is *a list of pre-existing subagents grouped together*.

**2. Tasks directory** — `~/.claude/tasks/<team-name>/`
- Holds one JSON file per task — `1.json`, `2.json`, etc.
- Schema (key fields per file):
  ```json
  {
    "id": "1",
    "subject": "QA: Core pages",
    "description": "Detailed instructions...",
    "status": "pending | in_progress | completed",
    "owner": "<member name>"
  }
  ```
- **The task files are both the queue and the lock.** A teammate calls `TaskUpdate()` to write its name into `owner` and flip `status` from `pending` to `in_progress`. Other teammates polling `TaskList()` see the `owner` field and skip that task. When work finishes, the owner flips `status` to `completed`.

### Coordination tools (visible to teammates as MCP-style tools)
- `TaskList()` — read all tasks for the team.
- `TaskUpdate(id, ...)` — claim, change status, change owner.
- `SendMessage(to, message)` — direct teammate-to-teammate message, identified by `name` from `config.json`.

**The on-disk task files plus `SendMessage` are the only coordination channels.** No shared memory, no global state. If a teammate wants to influence another teammate's decision, the only paths are: (a) write a task they'll pick up, (b) message them directly, or (c) update a task's `description` field that they're already working on.

### Enabling the feature
- Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `~/.claude/settings.json` (or env).
- Disabled by default. Without it, the `~/.claude/teams/` and `~/.claude/tasks/` directories don't exist.

### Why the lab uses a proxy

This lab's `app/` exercise (below) uses three parallel subagents arguing + a synthesizer — *not* a real team. So you won't see `~/.claude/teams/` or `~/.claude/tasks/` populated by doing this exercise alone. The proxy gives you the **competing-hypotheses → synthesis** mental model. The Under-the-hood section above is the **mechanism** mental model. Together you can answer both:
- *"What does it feel like when N agents disagree and one of them synthesizes?"* (proxy answers this)
- *"How would N teammates actually coordinate on disk if you turned the real feature on?"* (this section answers this)

**Files to inspect during the exercise (optional, requires the experimental flag):**
```bash
# Only if you've enabled CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS and run a real team:
ls ~/.claude/teams/
cat ~/.claude/teams/<team>/config.json | jq .
ls ~/.claude/tasks/<team>/
cat ~/.claude/tasks/<team>/1.json | jq .   # watch status/owner mutate live
```

If you skip the optional step, you'll still have transcribed the schemas in your own words — see Step 2 below.

See [../ON-DISK.md](../ON-DISK.md) for the cross-mode table.

## Before you start
- [ ] `lab/04-agent-teams/app/` exists and is its own git repo with one "baseline" commit
- [ ] `cd app && git log --oneline` shows one commit, tree is clean
- [ ] Two terminals open in `lab/04-agent-teams/app/` — one for Claude, one for git inspection
- [ ] [OBSERVATIONS.md](OBSERVATIONS.md) open and empty

## Steps

### Step 1 — Snapshot the starting state and open Claude
Terminal 2:
```
git log --oneline
git status
```

Terminal 1:
```
claude
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Starting commit hash
- `git status` output (expect: clean)

### Step 1b — Transcribe the on-disk schemas in your own words
Before running the proxy, re-read the **Under the hood** section above and transcribe the two schemas (team config + task) in your own words. Don't paraphrase — internalize what each field is *for*.

**Checkpoint (paste in OBSERVATIONS.md):**
- Your-words schema for `~/.claude/teams/<team>/config.json` — what does `members[]` contain? What does `agentId` connect to?
- Your-words schema for `~/.claude/tasks/<team>/<id>.json` — what role does `status` play? What about `owner`?
- One sentence: why is writing your name to the `owner` field the same thing as "claiming a lock"?

This mental model is the foundation of everything that follows.

### Step 1c — Optional: enable real agent teams and inspect
*Skip this step if you don't want to enable the experimental flag — the rest of the exercise still works.*

If you do enable it (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `~/.claude/settings.json`), run a tiny real team in a *throwaway directory* (not this lab's `app/`) and watch the files appear:
```
ls ~/.claude/teams/
cat ~/.claude/teams/<team>/config.json | jq .
ls ~/.claude/tasks/<team>/
cat ~/.claude/tasks/<team>/1.json | jq .
# Then trigger work and watch the same file mutate:
watch -n 1 'cat ~/.claude/tasks/<team>/1.json | jq .'
```

**Checkpoint (paste in OBSERVATIONS.md):**
- If you did this step: paste `config.json` and one mutating `task.json`. Note the moment `status` flipped from `pending` to `in_progress` and `owner` was set.
- If you skipped this step: write "skipped — using schemas from the blog" and move on. *That's a fine answer; the proxy below still teaches the behavioral side.*

### Step 2 — Dispatch the three competing positions
Prompt:
```
Spawn three parallel subagents to argue how the frontend should handle a failed API request.
Each takes a position and must argue its case AND point out weaknesses in the other two.

Position 1: Show a toast notification and let the user retry manually.
Position 2: Auto-retry silently with exponential backoff (max 3 attempts).
Position 3: Show the error inline next to the affected todo item.

Do NOT synthesize yet. Just return the three arguments side by side.
```

**Look at:** does Claude actually spawn three subagents in parallel, or does it call them sequentially? You should see three concurrent delegation indicators.

In terminal 2 (while they're running):
```
git status
git log --oneline
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Three subagents spawned in parallel? (yes / no — describe what you saw)
- `git status` (expect: clean — this is deliberation, not implementation)
- `git log --oneline` (expect: still one commit)

### Step 3 — Read the three positions BEFORE seeing any synthesis
Read each argument carefully. **Before going to Step 4**, write down which one you find most convincing and why.

**Checkpoint (paste in OBSERVATIONS.md):**
- Your pre-synthesis pick: 1, 2, or 3?
- One sentence on why

### Step 4 — Ask for the synthesis
Prompt:
```
Now synthesize a recommendation. Pull pieces from any of the three positions —
you don't have to pick exactly one. Justify each choice you make.
```

**Look at:** does the synthesis pick one position outright, or pull pieces from multiple? A good synthesis usually borrows.

**Checkpoint (paste in OBSERVATIONS.md):**
- Did the synthesis pick one outright, or borrow from multiple?
- Was it the same as your pre-synthesis pick? (yes / no)
- If different — what changed your mind, or what did the synthesizer see that you didn't?

### Step 5 — Implement the synthesized choice
Prompt:
```
Now implement the synthesized recommendation. Make the actual code changes.
Commit when done with a clear message.
```

In terminal 2, after Claude finishes:
```
git status
git log --oneline
git diff HEAD~1
```

**Checkpoint (paste in OBSERVATIONS.md):**
- Files changed (paste from `git diff --stat HEAD~1`)
- Are those the exact files the synthesis named? Anything extra?
- Commit message used

### Step 6 — Read the sidebar below
Read **What real agent teams add** at the bottom of this file. Then:

**Checkpoint (paste in OBSERVATIONS.md):**
- Name two things real agent teams add that this proxy didn't simulate.
- Name the two file paths where a real team would store its state (without re-reading the Under-the-hood section).

## Final reflection (write in OBSERVATIONS.md)

1. What did this mode (or its proxy) do that a plain `claude` session couldn't?
2. What part felt like overkill?
3. If this mode didn't fit your task, which of the other four would you reach for next?
4. **Git evidence:** paste the final `git log --oneline --graph --all`. The implementation commit should touch only the synthesis-named files — does it?
5. **On-disk evidence:** paste the two file paths a real team would use, and the schema-in-your-words you wrote in Step 1b. (If you did Step 1c, paste a `task.json` showing `owner` and `status` set.) Note which field made the file-locking-as-coordination idea click.

## Sidebar — what real agent teams add that this proxy doesn't simulate

The cheap proxy you just ran gives you the *competing hypotheses → synthesis* mental model. Real agent teams add three things on top:

1. **Inter-agent messaging during the work.** The teammates can ask each other questions, share intermediate findings, and negotiate. In the proxy, each subagent argues in isolation and you (or the synthesizer) reconcile at the end.
2. **A shared task list with task hand-off.** A lead agent splits the project, hands tasks to teammates, and teammates can pull from the queue. The proxy has no queue and no lead.
3. **Mid-flight intervention.** You can attach to any individual teammate while they're working and steer them. With the proxy, the subagents are fire-and-forget.

It also costs roughly N× a full session (one per teammate), versus the proxy's ~3× one subagent call.

You don't need to turn the real thing on for this lab. The mental model is what transfers.

## When agent teams are the right choice (real or proxy)
- The problem genuinely has *multiple perspectives* worth seeing side by side before deciding (architecture options, API design tradeoffs)
- A project naturally splits into roles (researcher + implementer + tester) that benefit from coordination

## When they're the wrong choice
- You can describe the work in one paragraph and a single session would just do it — coordination overhead is pure cost
- The "team" would just be N copies of the same job → that's Agent view (independent) or /batch (mechanical), not teams (coordinated)

## Token cost notes
- Proxy (this exercise): roughly 3-4× a single subagent call.
- Real teams: roughly N× a full session, plus messaging overhead. Use sparingly.

## Compared to its neighbors in this lab
- **vs. Subagents (01):** subagents are the building block. Teams (and this proxy) compose multiple subagents with synthesis.
- **vs. Agent view (03):** agent view rows are independent. Team members talk to each other.
- **vs. /batch (05):** /batch splits *one* instruction across N workers doing the same kind of work. Teams give *different* roles to different members.

## Reference
- [../../README.md](../../README.md) Agent teams row
- [../../plan.md](../../plan.md) Exercise 5
- Docs: https://code.claude.com/docs/en/agent-teams
