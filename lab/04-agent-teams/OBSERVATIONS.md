# Observations — Mode 04: Agent teams (proxy)

> Fill these in as you go. Pasted git output is required — empty blocks mean the step wasn't actually done.

## Step 1 — Starting state

Starting commit hash:

```
$ git status
(paste — expect: clean)
```

## Step 1b — Schemas in your own words

Schema for `~/.claude/teams/<team>/config.json` (your words):

Schema for `~/.claude/tasks/<team>/<id>.json` (your words):

Why is writing your name to the `owner` field the same thing as "claiming a lock"? (one sentence):

## Step 1c — Optional real-team inspection

Did the experimental flag and run a real team? (yes / no):

If yes:
```
$ cat ~/.claude/teams/<team>/config.json | jq .
(paste)
```

```
$ cat ~/.claude/tasks/<team>/1.json | jq .   # at one moment during the run
(paste)
```

Did you see `status` flip and `owner` get set? (yes / no — what you saw):

If no — skipped — relying on the blog's schema description: (acknowledge here)

## Step 2 — Three competing positions dispatched

Three subagents spawned in parallel? (yes / no — describe):

```
$ git status
(paste — expect: clean)
```

```
$ git log --oneline
(paste — still one commit)
```

## Step 3 — Pre-synthesis pick

Your pick (1 / 2 / 3):

One-sentence reason:

## Step 4 — Synthesis read

Pick one outright, or borrow from multiple?:

Same as your pre-synthesis pick? (yes / no):

If different — what changed your mind, or what did the synthesizer see?:

## Step 5 — Implementation committed

```
$ git diff --stat HEAD~1
(paste)
```

Files match the synthesis? Anything extra?:

Commit message used:

## Step 6 — Sidebar read

Two things real agent teams add that the proxy doesn't simulate:

1.

2.

Two file paths a real team would use (from memory, don't peek):

1.

2.

## Final reflection

### 1. What did this mode (or its proxy) do that a plain `claude` session couldn't?

### 2. What part felt like overkill?

### 3. If this mode didn't fit, which of the other four would you reach for?

### 4. Git evidence

```
$ git log --oneline --graph --all
(paste)
```

Did the implementation commit touch *only* the synthesis-named files? (yes / no — what else?):

### 5. On-disk evidence

Two file paths a real team uses:

1.
2.

Schema-in-your-words for tasks (from Step 1b):

If you did Step 1c — paste a `task.json` showing `owner` and `status`:
```
(paste)
```

Which field made the file-locking-as-coordination idea click? (one sentence):
