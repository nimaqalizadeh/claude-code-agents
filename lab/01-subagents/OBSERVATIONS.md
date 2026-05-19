# Observations — Mode 01: Subagents

> Fill these in as you go. Pasted git output is required — empty blocks mean the step wasn't actually done.

## Step 1 — Plain session opened

Starting commit hash:

Starting context %:

```
$ git status
(paste — expect: clean)
```

## Step 2 — Explore subagent runs read-only audit

```
$ git status
(paste — expect: still clean)
```

```
$ git log --oneline
(paste — expect: still one commit)
```

Context % movement (how much did the main context grow?):

Number of items in the returned list:

## Step 3 — Custom `api-tester` subagent created

Tools enabled for `api-tester`:

Why Haiku for this subagent (one sentence):

## Step 3b — Subagent file on disk

```
$ cat ~/.claude/agents/api-tester.md
(paste the whole file)
```

`tools:` lists only the four you selected, Write/Edit absent? (yes / no):

What clicked when you saw this file (one sentence):

## Step 4 — api-tester runs against the live backend

```
$ git status
(paste)
```

```
$ git log --oneline
(paste — still one commit)
```

Summary returned (2-3 lines, your paraphrase):

## Step 4b — Transcripts on disk

```
$ ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -5
(paste)
```

```
$ wc -l ~/.claude/projects/*$ENCODED*/*.jsonl
(paste)
```

Which JSONLs are biggest, and what does that tell you?:

## Step 5 — Tried to make read-only subagent write

What happened when you asked it to write code:

```
$ git status
(paste — expect: clean)
```

```
$ git diff
(paste — expect: empty)
```

## Final reflection

### 1. What did this mode do that a plain `claude` session couldn't?

### 2. What part felt like overkill?

### 3. If this mode didn't fit, which of the other four would you reach for?

### 4. Git evidence

```
$ git log --oneline --graph --all
(paste)
```

```
$ git branch -a
(paste)
```

### 5. On-disk evidence

```
$ cat ~/.claude/agents/api-tester.md
(paste)
```

```
$ wc -l ~/.claude/projects/*$ENCODED*/*.jsonl
(paste)
```

Which field or file made the mode click for you? (one sentence):
