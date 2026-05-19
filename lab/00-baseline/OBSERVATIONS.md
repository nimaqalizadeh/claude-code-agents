# Observations — Step 0: Baseline (plain Claude Code)

> Fill these in as you go. Pasted git output is required — empty blocks mean the step wasn't actually done.

## Step 1 — Plain session opened

Starting context %:

Subagents visible from `/agents`:

## Step 2 — Build prompt run

Files created (count, names if memorable):

End-of-session context %:

## Step 3 — Both halves run

Worked first try? (yes / how many fixes):

## Step 4 — Initial commit

```
$ git log --oneline
(paste)
```

## Step 4b — Session transcript located on disk

Encoded-cwd directory name (slashes replaced with dashes):

```
$ ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -3
(paste)
```

JSONL first-message excerpt (10-15 lines):
```
(paste)
```

Notes on the format (one sentence — what surprised you?):

## Step 5 — HOW-TO-RUN.md added

```
$ git log --oneline
(paste — should be two lines now)
```

## Step 6 — Fan-out to 5 mode dirs

```
$ for d in ...; do git -C lab/$d/app log --oneline; done
(paste — five identical one-commit outputs)
```

## Final reflection

### 1. How much main-session context did the build burn?

### 2. What's the simplest task that would push you off plain `claude` to one of the five modes?

### 3. Git evidence

`lab/00-baseline/` final log:
```
(paste)
```

One of the copied app/ repos:
```
(paste)
```
