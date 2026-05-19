# Observations — Mode 02: Worktrees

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

## Step 2 — `mark-done` worktree created

Worktree path that appeared:

Branch name that appeared:

```
$ git worktree list
(paste — expect: two entries)
```

## Step 2b — Worktree's git metadata on disk

```
$ ls .git/worktrees/mark-done/
(paste)
```

```
$ cat .git/worktrees/mark-done/HEAD
(paste — single line)
```

```
$ cat .git/worktrees/mark-done/commondir
(paste — single line)
```

```
$ cat .git/worktrees/mark-done/gitdir
(paste — single line)
```

One-sentence explanation — why does this layout let two sessions edit App.tsx without conflict?:

## Step 3 — `todo-count` worktree created (both running)

```
$ git worktree list
(paste — expect: three entries)
```

```
$ git branch -a
(paste — expect: three branches)
```

## Step 4 — In-flight diff comparison

Files modified in worktree A (mark-done):

Files modified in worktree B (todo-count):

Did they both touch `App.tsx`? (yes / no):

If yes — which lines did each one touch?:

## Step 5 — Merge in order

Did `git merge todo-count` conflict? (yes / no):

If yes — file, lines, resolution:

## Step 6 — Verify merged result

```
$ git log --oneline --graph --all
(paste — should show two branches merged into main)
```

Both features work in the browser? (yes / no, what's broken if no):

## Step 7 — Cleanup

```
$ git worktree list
(paste — expect: back to one entry)
```

```
$ git branch -a
(paste)
```

## Final reflection

### 1. What did this mode do that a plain `claude` session couldn't?

### 2. What part felt like overkill?

### 3. If this mode didn't fit, which of the other four would you reach for?

### 4. Git evidence — which lines came from where

```
$ git log --oneline --graph --all
(paste)
```

```
$ git branch -a
(paste)
```

In prose: which commits were from agent A, which from agent B, which from your merge?

### 5. On-disk evidence

```
$ cat .git/worktrees/<n>/HEAD
(paste — captured before cleanup)
```

```
$ cat .git/worktrees/<n>/commondir
(paste)
```

Which field made the isolation mechanism click? (one sentence):
