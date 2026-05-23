# claude-code-agents

How to use different Claude Code agents to handle parallel work.

Compare the ways Claude Code can take on multiple tasks at once:

- subagents,
- agent view,
- agent teams,
- and isolated worktree sessions.
  each parallelize work in a different way. The right one depends on whether you want to stay in each conversation yourself, hand tasks off and check back later, or have Claude coordinate a group of workers for you.

## The hands-on lab

If the table below doesn't make any one mode click, the [lab/](lab/) directory walks you through all five with your hands on the keyboard.

The shape:

1. **Build one tiny todo app** in `lab/00-baseline/` — your guinea pig.
2. **Copy it into five sibling directories**, one per mode (each becomes its own independent git repo so you can compare cleanly).
3. **In each mode's dir, run a representative exercise** that plays to *that mode's* strengths — a read-only audit for subagents, two parallel features for worktrees, three housekeeping jobs for agent view, a competing-hypotheses debate for agent teams, a mechanical mass change for `/batch`.
4. **Compare** what each mode did (via `git log` / `git diff`), how it did it (via the files Claude actually wrote under `~/.claude/`), and which one you'd reach for next time.

Each mode dir has an `INSTRUCTIONS.md` (numbered recipe) and an `OBSERVATIONS.md` (you fill it in as you go — that's the deliverable of the lab). Start at [lab/README.md](lab/README.md).

The apps are throwaway. The learning is in your filled-in observations.

## The conceptual table

| Approach                                                   | What it gives you                                                                                                                        | Use it when                                                                                                                 |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [Subagents](https://code.claude.com/docs/en/sub-agents)    | Delegated workers inside one session that do a side task in their own context and return a summary                                       | A side task would flood your main conversation with search results, logs, or file contents you won’t reference again        |
| [Agent view](https://code.claude.com/docs/en/agent-view)   | One screen to dispatch and monitor sessions running in the background, opened with `claude agents`. Research preview                     | You have several independent tasks and want to hand them off, check status at a glance, and step in only when one needs you |
| [Agent teams](https://code.claude.com/docs/en/agent-teams) | Multiple coordinated sessions with a shared task list and inter-agent messaging, managed by a lead. Experimental and disabled by default | You want Claude to split a project into pieces, assign them, and keep the workers in sync                                   |
| [Worktrees](https://code.claude.com/docs/en/worktrees)     | Separate git checkouts so parallel sessions never touch each other’s files                                                               | You’re running several sessions yourself, or your subagents edit overlapping files                                          |
| [`/batch`](https://code.claude.com/docs/en/commands)       | A planned split of one large change into 5 to 30 worktree-isolated subagents that each open a pull request                               | A repo-wide migration or mechanical refactor you can describe in one instruction                                            |
