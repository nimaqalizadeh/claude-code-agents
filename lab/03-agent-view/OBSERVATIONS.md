# Observations — Mode 03: Agent view

> Fill these in as you go. Pasted git output is required — empty blocks mean the step wasn't actually done.

## Step 1 — Starting state

```
$ git log --oneline --graph --all
(paste)
```

```
$ git worktree list
(paste — expect: one entry)
```

```
$ git branch -a
(paste — expect: one branch)
```

## Step 2 — Agent view UI opened

What does the UI look like (1-2 sentences):

## Step 3 — Three jobs dispatched

```
$ git worktree list
(paste — expect: three new entries)
```

```
$ git branch -a
(paste — expect: three new branches)
```

Names of the three new branches:

## Step 3b — On-disk inspection

```
$ git worktree list
(paste — N+1 entries)
```

```
$ ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -10
(paste)
```

```
$ ls ~/.claude/ | grep -iE "agent-view|rows|sessions"
(paste — likely empty)
```

One sentence — how does the absence of a coordinator file shape what agent view can and can't do?:

## Step 4 — Navigation without attaching

Which row turned yellow first? Why did it need input?:

Which row went green first?:

## Step 5 — Attached to a yellow row

What was it stuck on?:

Were the other two rows still progressing while attached? (yes / no):

## Step 6 — All green, inspect

```
$ git branch -a
(paste)
```

```
$ git log --oneline --graph --all
(paste)
```

## Step 7 — Merged into main

Any conflicts? Which one(s)?:

How resolved?:

```
$ git log --oneline --graph --all
(paste — after merges)
```

## Step 8 — Verified and cleaned up

All three changes present in the app? (yes / no, what's missing if no):

```
$ git worktree list
(paste — expect: one entry)
```

## Final reflection

### 1. What did this mode do that a plain `claude` session couldn't?

### 2. What part felt like overkill?

### 3. If this mode didn't fit, which of the other four would you reach for?

### 4. Git evidence — which commits from which agent

```
$ git log --oneline --graph --all
(paste)
```

```
$ git branch -a
(paste)
```

In prose: which commits came from which of the three agents?

### 5. On-disk evidence

```
$ git worktree list   # captured during the run, when all 3 rows were active
(paste)
```

What does this picture say about agent view's capabilities (one sentence)?:
