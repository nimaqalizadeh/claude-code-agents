# Lab — Five Claude Code agent modes, hands-on

A self-contained tutorial for **feeling the difference** between Claude Code's five parallel-work modes. You build one tiny todo app, then put each mode through a representative exercise. Git tracks what each mode actually does, so the agents stop being "words on a screen" and start being diffs you can read.

> **You don't need to keep the apps.** The artifact of this lab is the `OBSERVATIONS.md` files you fill in and the `COMPARISON.md` table at the end.

## Order (recommended)

| # | Mode | What you'll feel | Time |
|---|------|------------------|------|
| 00 | [Baseline — plain `claude`](00-baseline/INSTRUCTIONS.md) | The default. Your control group. | ~10 min |
| 01 | [Subagents](01-subagents/INSTRUCTIONS.md) | In-session delegation. Main context stays small. | ~10 min |
| 02 | [Worktrees](02-worktrees/INSTRUCTIONS.md) | File isolation. Two sessions, same file, no race. | ~10 min |
| 03 | [Agent view](03-agent-view/INSTRUCTIONS.md) | Multiplexer for independent jobs you check in on. | ~10 min |
| 04 | [Agent teams](04-agent-teams/INSTRUCTIONS.md) | Competing perspectives + synthesis. (Cheap-shape proxy — see file.) | ~10 min |
| 05 | [/batch](05-batch/INSTRUCTIONS.md) | One mass instruction → N reviewable PRs. | ~10 min |

This order goes cheap → expensive and simple → specialized. You can skip ahead, but each mode's "wrong choice when…" section references the others, so reading in order makes the comparisons land.

## How each mode dir is structured

```
0N-mode-name/
├── INSTRUCTIONS.md   # numbered recipe — read while you work
├── OBSERVATIONS.md   # blank slots — fill in as you go (this is the deliverable)
└── app/              # copy of the baseline, its own git repo
```

The `app/` directory **doesn't exist yet** — you create it after Step 0 by running the fan-out script (in `00-baseline/INSTRUCTIONS.md`, Step 6).

## What's tracked by which git repo

- **Parent repo (`claude-code-agents/`)**: only the scaffolding — these instructions, your observations, the comparison table. `.gitignore` excludes `lab/*/app/` so nested app history doesn't pollute it.
- **Each `lab/0N-*/app/`**: its own independent repo. Worktrees, branches, and PRs each mode creates are inspectable in isolation with plain `git` commands. Every exercise starts from the same first commit so diffs across modes are comparable.

## Filling in OBSERVATIONS.md

Every `OBSERVATIONS.md` has two kinds of slots:

1. **Git output blocks** — paste the raw command output. These prove the exercise actually happened.
2. **Prose questions** — short answers in your own words. These force you to articulate what you saw.

A complete OBSERVATIONS.md has *both* filled in for every step. An OBSERVATIONS.md with empty git blocks means the exercise wasn't really done.

## After all five modes — COMPARISON.md

Fill in [COMPARISON.md](COMPARISON.md). If two rows end up identical in the "Task I'd use it for next" column, you didn't differentiate those two modes enough — go back and re-run the weaker one with a sharper task.

## Quick reference — what's on disk for each mode

[ON-DISK.md](ON-DISK.md) is the consolidated table of *what files Claude actually writes* for each of the five modes. Each `INSTRUCTIONS.md` has its own deep dive in its **Under the hood** section, but `ON-DISK.md` is the one-screen comparison — use it as a cheat-sheet during the lab and as a reference card afterward.

## References baked into the lab

- [../README.md](../README.md) — the conceptual table; opens each `INSTRUCTIONS.md`.
- [../plan.md](../plan.md) — single-session walkthrough; exercise prompts originate here.
- [alexop.dev — *From Tasks to Swarms*](https://alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code/) — canonical source for the agent-teams on-disk schemas; the blog-style depth in every mode's **Under the hood** section is modeled on it.
- Claude Code docs (linked from each mode's INSTRUCTIONS.md).
