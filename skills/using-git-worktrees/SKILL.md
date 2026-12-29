---
name: using-git-worktrees
description: Use when starting brainstorming, systematic debugging, or any task where the human partner has not yet chosen the git environment to work in
---

# Using Git Worktrees

## Overview

Inspect the git environment, show your human partner the choices that match what you found, and prepare the workspace they pick: the current branch, a new branch, or an isolated worktree.

**Core principle:** Detect first. Let your human partner choose. Prepare only the chosen environment.

**Announce at start:** "I'm using the using-git-worktrees skill to check the git environment and choose where to work."

**HARD-GATE:** Do not start the task's work (writing code, design docs, fixes, or tests) until your human partner chooses an environment and you have prepared it. If they already chose one in their instructions or conversation, use that choice and say so.

Set these before running any option's commands:
- `NEW_BRANCH` — a short descriptive branch name for the task; tell your human partner which name you chose.
- `COMMIT_MSG` — a message that describes the uncommitted changes; read `git status` and `git diff` first.

## Step 0: Detect Existing Isolation

```bash
if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
    GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
    BRANCH=$(git branch --show-current)
    START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
    TOPLEVEL=$(git rev-parse --show-toplevel)
    SUPERPROJECT=$(git rev-parse --show-superproject-working-tree 2>/dev/null || true)
    IN_WORKTREE=no
    if [ "$GIT_DIR" != "$GIT_COMMON" ] && [ -z "$SUPERPROJECT" ]; then
        IN_WORKTREE=yes
    fi
    printf 'GIT_REPO=yes\nGIT_DIR=%s\nGIT_COMMON=%s\nBRANCH=%s\nSTART_HEAD=%s\nTOPLEVEL=%s\nSUBMODULE=%s\nIN_WORKTREE=%s\n' \
        "$GIT_DIR" "$GIT_COMMON" "$BRANCH" "$START_HEAD" "$TOPLEVEL" \
        "$([ -n "$SUPERPROJECT" ] && echo yes || echo no)" "$IN_WORKTREE"
else
    printf 'GIT_REPO=no\n'
fi
```

Read the output:
- `GIT_REPO=no` → **Case 1**.
- `IN_WORKTREE=yes` → **Case 2.2 / 2.4**. Do not create another worktree.
- `START_HEAD=unborn` → git is initialized but has no commits. Use **Case 1**, skipping `git init`.
- `SUBMODULE=yes` → you are in a submodule, not a linked worktree. Treat it as a normal checkout.
- `IN_WORKTREE=no` and `BRANCH` is empty (detached HEAD) → ask your human partner which environment they want before doing anything else. If they want a branch: `git switch -c "$NEW_BRANCH"`, then re-run Step 0.
- Otherwise, run Step 1.

Keep `START_HEAD` visible: native worktree tools need it to verify the new worktree starts from the chosen commit.

## Step 1: Check Repository State

Run this only in a normal checkout with at least one commit.

```bash
DIRTY=no
[ -n "$(git status --porcelain)" ] && DIRTY=yes

REMOTES=$(git remote)
HAS_REMOTE=no
[ -n "$REMOTES" ] && HAS_REMOTE=yes

UPSTREAM=$(git rev-parse --abbrev-ref --symbolic-full-name '@{upstream}' 2>/dev/null || true)
FETCH=skipped
AHEAD=unknown
BEHIND=unknown
if [ -n "$UPSTREAM" ]; then
    remote="${UPSTREAM%%/*}"
    if git fetch --quiet "$remote"; then
        FETCH=ok
        COUNTS=$(git rev-list --left-right --count "HEAD...$UPSTREAM" 2>/dev/null || true)
        if [ -n "$COUNTS" ]; then
            AHEAD=$(printf '%s\n' "$COUNTS" | awk '{print $1}')
            BEHIND=$(printf '%s\n' "$COUNTS" | awk '{print $2}')
        fi
    else
        FETCH=failed
    fi
fi

printf 'DIRTY=%s\nHAS_REMOTE=%s\nUPSTREAM=%s\nFETCH=%s\nAHEAD=%s\nBEHIND=%s\n' \
    "$DIRTY" "$HAS_REMOTE" "$UPSTREAM" "$FETCH" "$AHEAD" "$BEHIND"
```

- `HAS_REMOTE=no` → **Case 2.3**: use 2.3.1 if `DIRTY=yes`, otherwise 2.3.2.
- `HAS_REMOTE=yes` and `UPSTREAM` is empty → this branch tracks no remote branch, so behind/ahead is unknown. Tell your human partner. If they want tracking, ask which remote branch to track, run `git branch --set-upstream-to=<remote>/<branch>`, then re-run Step 1. If they do not, use **Case 2.3** (no pull).
- `FETCH=failed` → remote state could not be checked. Tell your human partner and ask whether to retry or continue without pulling. Do not offer a pull option; if they continue, use **Case 2.3**.
- `FETCH=ok`:
  - `AHEAD=0` and `BEHIND=0` → up to date with `<UPSTREAM>`. Use **2.1.3** if `DIRTY=yes`, otherwise **2.1.4**.
  - `BEHIND>0` and `AHEAD=0` → use **2.1.1** if `DIRTY=yes`, otherwise **2.1.2**.
  - `AHEAD>0` and `BEHIND=0` → remote is behind your local branch. Use **2.1.3** if `DIRTY=yes`, otherwise **2.1.4**.
  - `AHEAD>0` and `BEHIND>0` → diverged. Stop and ask your human partner whether to rebase or merge before offering options. If dirty, commit first as in 2.1.3. Rebase: `git pull --rebase`; merge: `git pull --no-rebase`. After it succeeds, re-run Step 1.

Present the three choices for the matched case and wait for your human partner's choice before running anything.

## Case 1: No Git Repository

Offer your human partner:
1. Initialize git and make a local commit, then work on the current branch.
2. Initialize git and make a local commit, then create a new branch and work there.
3. Initialize git and make a local commit, then create an isolated worktree and work there.

Run:

```bash
git init
git add -A
git commit --allow-empty -m "Initial commit"
git branch -M main
```

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

If `START_HEAD=unborn` (git already initialized), skip `git init`. If the commit fails because the git identity is not configured, ask your human partner to configure it and retry.

## Case 2.2 / 2.4: Already in a Worktree

Report: "Already in isolated worktree at `<TOPLEVEL>` on branch `<BRANCH>`." For detached HEAD, say "(detached HEAD)".

Ask your human partner: "Continue in this worktree?"
- Yes: go to Step 2.
- No: use your harness's worktree-exit tool if available. Otherwise return to the main checkout:

  ```bash
  MAIN_ROOT=$(git worktree list --porcelain | awk '/^worktree / {print $2; exit}')
  cd "$MAIN_ROOT"
  ```

  Then re-run Step 0 from there and offer the matching choices. Do not remove the worktree.

## Case 2.1.1: Behind Remote, With Uncommitted Changes

Offer:
1. Pull the latest remote commits and commit the uncommitted changes locally, then work on the current branch.
2. Pull the latest remote commits and commit the uncommitted changes locally, then create a new branch from the current branch and work there.
3. Pull the latest remote commits and commit the uncommitted changes locally, then create a worktree from the current branch and work there.

Common commands (commit first, then rebase onto the remote so the local commit sits on top of the latest remote commit):

```bash
git add -A
git commit -m "$COMMIT_MSG"
git pull --rebase
```

If the commit or rebase fails or conflicts, stop and ask your human partner.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Case 2.1.2: Behind Remote, Clean Tree

Offer:
1. Pull the latest remote commits, then work on the current branch.
2. Pull the latest remote commits, then create a new branch from the current branch and work there.
3. Pull the latest remote commits, then create a worktree from the current branch and work there.

Common command:

```bash
git pull --ff-only
```

If it fails, stop and ask your human partner.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Case 2.1.3: Remote Behind Local, With Uncommitted Changes

Offer:
1. Commit the uncommitted changes locally, then work on the current branch.
2. Commit the uncommitted changes locally, then create a new branch from the current branch and work there.
3. Commit the uncommitted changes locally, then create a worktree from the current branch and work there.

Common commands:

```bash
git add -A
git commit -m "$COMMIT_MSG"
```

If the commit fails, stop and ask your human partner.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Case 2.1.4: Remote Behind Local, Clean Tree

Offer:
1. Work on the current branch.
2. Create a new branch from the current branch and work there.
3. Create a worktree from the current branch and work there.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Case 2.3.1: No Remote, With Uncommitted Changes

Offer:
1. Commit the uncommitted changes locally, then work on the current branch.
2. Commit the uncommitted changes locally, then create a new branch from the current branch and work there.
3. Commit the uncommitted changes locally, then create a worktree from the current branch and work there.

Common commands:

```bash
git add -A
git commit -m "$COMMIT_MSG"
```

If the commit fails, stop and ask your human partner.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Case 2.3.2: No Remote, Clean Tree

Offer:
1. Work on the current branch.
2. Create a new branch from the current branch and work there.
3. Create a worktree from the current branch and work there.

Then:
- Choice 1: stay on the current branch.
- Choice 2: `git switch -c "$NEW_BRANCH"`
- Choice 3: create a worktree (see Creating an Isolated Worktree).

## Creating an Isolated Worktree

If an earlier step pulled or committed changes (for example, the common commands in Cases 2.1.1–2.1.3 or 2.3.1), refresh the base commit before creating a worktree:

```bash
START_HEAD=$(git rev-parse HEAD)
```

### Native Worktree Tools (preferred)

Look for a native worktree tool: `EnterWorktree`, `create_worktree`, `WorktreeCreate`, a `/worktree` command, or a `--worktree` flag. If you have one, use it (passing `<START_HEAD>` and `<NEW_BRANCH>` if the tool accepts a base ref and a branch name), then verify the base commit before Step 2.

Native tools handle directory placement, branch creation, and cleanup automatically. Using `git worktree add` when you have a native tool creates phantom state your harness can't see or manage.

**Work in the new worktree.** Some tools move your session into it (`EnterWorktree` does); others (`create_worktree`) leave you in your current checkout and return the new path. Run the base check below, Step 2, Step 3, and all of the work in that new worktree path, not in the checkout you started from.

**Verify the base commit before Step 2.** Skip this check if `<START_HEAD>` is `unborn`. A native tool may start the new worktree from the remote default branch instead of `<START_HEAD>`, leaving behind local commits such as a just-written design doc or plan. Run this in the new worktree:

```bash
if [ "$(git rev-parse HEAD)" != "<START_HEAD>" ]; then
    if git merge-base --is-ancestor HEAD "<START_HEAD>"; then
        git merge --ff-only "<START_HEAD>"
    elif ! git merge-base --is-ancestor "<START_HEAD>" HEAD; then
        echo "DIVERGED: worktree=$(git rev-parse --short HEAD) start=<START_HEAD>"
    fi
fi
```

If it prints `DIVERGED:` (or `git merge --ff-only` fails), stop and ask your human partner which commit to build on before resetting anything. Otherwise continue to Step 2.

Only proceed to the git fallback if you have no native worktree tool available.

### Git Worktree Fallback

#### Directory Selection

Follow this priority order. Explicit user preference always beats observed filesystem state.

1. **Check your instructions for a declared worktree directory preference.** If the user has already specified one, use it without asking.

2. **Check for an existing project-local worktree directory:**
   ```bash
   ls -d .worktrees 2>/dev/null     # Preferred (hidden)
   ls -d worktrees 2>/dev/null      # Alternative
   ```
   If found, use it. If both exist, `.worktrees` wins.

3. **If there is no other guidance available**, default to `.worktrees/` at the project root.

#### Safety Verification (project-local directories only)

Skip this check if the selected directory is outside the repository (for example, an external path declared in your instructions — `git check-ignore` exits 128 outside the repository).

**MUST verify a project-local directory is ignored before creating the worktree** (substitute the project-local directory selected above, e.g. `.worktrees`):

```bash
git check-ignore -q "<project-local-worktree-dir>/"
```

**If NOT ignored (exit 1):** Add to `.gitignore`, commit the change, then proceed.

**Why critical:** Prevents accidentally committing worktree contents to repository.

#### Create the Worktree

Run this from the repository root. Set `LOCATION` to the selected directory (for example `.worktrees`) and `BRANCH_NAME` to `$NEW_BRANCH`.

```bash
# Determine path based on chosen location
worktree_path="$LOCATION/$BRANCH_NAME"

git worktree add "$worktree_path" -b "$BRANCH_NAME"
cd "$worktree_path"
```

**Sandbox fallback:** If `git worktree add` fails with a permission error (sandbox denial), tell the user the sandbox blocked worktree creation and you're working in the current directory instead. Then run setup and baseline tests in place.

## Step 2: Project Setup

Auto-detect and run appropriate setup:

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f poetry.lock ] || grep -q '\[tool\.poetry\]' pyproject.toml 2>/dev/null; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## Step 3: Verify Clean Baseline

Run tests to ensure workspace starts clean:

```bash
# Use project-appropriate command
npm test / cargo test / pytest / go test ./...
```

**If tests fail:** Report failures, ask whether to proceed or investigate.

**If tests pass:** Report ready.

### Report

```
Workspace ready at <full-path>
Branch: <branch-name>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## Quick Reference

| Situation | Action |
|-----------|--------|
| No git repository | Case 1: init + commit, then offer three choices |
| Git initialized, no commits | Case 1 commit commands (skip `git init`), then offer choices |
| Already in linked worktree | Ask whether to continue (2.2/2.4) |
| In a submodule | Treat as normal checkout |
| Detached HEAD | Ask partner before branching |
| Normal checkout, no remote | 2.3.1 dirty / 2.3.2 clean |
| Normal checkout, remote, behind | 2.1.1 dirty / 2.1.2 clean |
| Normal checkout, remote, ahead | 2.1.3 dirty / 2.1.4 clean |
| Normal checkout, remote, up to date | 2.1.3 / 2.1.4 choices, no pull |
| Normal checkout, diverged | Ask partner: rebase or merge |
| Fetch failed / no upstream | Tell partner; do not guess |
| Native worktree tool available | Creating an Isolated Worktree → Native Worktree Tools |
| No native tool | Creating an Isolated Worktree → Git Worktree Fallback |
| `.worktrees/` exists | Use it (verify ignored) |
| `worktrees/` exists | Use it (verify ignored) |
| Both exist | Use `.worktrees/` |
| Neither exists | Check instruction file, then default `.worktrees/` |
| Directory not ignored | Add to .gitignore + commit |
| Permission error on create | Sandbox fallback, work in place |
| Tests fail during baseline | Report failures + ask |
| No package.json/Cargo.toml | Skip dependency install |
| Plan touches multiple repos | Create a matching worktree in each repo, same branch name |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll pick an environment for them" | The human partner chooses. Present the three options for the detected state and wait. |
| "This is a worktree skill, so I should create a worktree" | Current branch and new branch are valid choices. Only create a worktree when chosen. |
| "I'm obviously not in a worktree — no need to check" | Run Step 0. Harness-created isolation and submodules both fool eyeballing; the detection commands settle it. |
| "Already in a worktree, I'll make another for this task" | Ask whether to continue in the current worktree instead. |
| "The branch is behind — I'll just pull" | Check for uncommitted changes first; commit them before `git pull --rebase` (2.1.1) or use `--ff-only` when clean (2.1.2). |
| "Fetch failed, I'll assume we're up to date" | Say the remote state is unknown and ask. Do not offer a pull option. |
| "`git worktree add` is quicker than hunting for a native tool" | A native tool (e.g. `EnterWorktree`) owns placement, branching, and cleanup. Bypassing it is the #1 mistake — it creates phantom state your harness can't see or manage. |
| "The worktree directory is surely ignored already" | Run `git check-ignore`. An unignored worktree directory commits the whole tree into the repo. |
| "Any directory name works" | Explicit instructions beat an existing project-local directory, which beats the `.worktrees/` default. |
| "The workspace is fresh — baseline tests can wait" | A dirty baseline makes every later failure ambiguous. Run the tests now; proceeding past failures is your human partner's call. |
