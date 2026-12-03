# Merging and Conflicts

A merge joins two lines of history, and when both lines changed the same place, you resolve the conflict before the merge can finish.

## Merge a branch

| Command | What it does |
| --- | --- |
| `git merge <branch>` | Merge the named branch into the current branch |
| `git merge --no-ff <branch>` | Always create a merge commit, even when a fast-forward is possible |
| `git merge --ff-only <branch>` | Merge only if it can fast-forward; otherwise stop |
| `git log --oneline --graph --decorate` | Show the merged history as a graph |

You merge into the branch you are on. Switch to the receiving branch first, then name the branch to bring in:

```bash
git switch main
git merge feature
```

The current branch receives the merge. The named branch does not change; its commits are now reachable from both labels.

A merge can finish in one of two ways. If the receiving branch has not moved since the other branch split from it, Git can fast-forward: it moves the receiving label to the other branch's commit. If both branches have new commits, Git creates a merge commit with two parents. `--no-ff` forces the second form even when a fast-forward is possible, which keeps a visible record that a branch existed.

## Fast-forward or true merge

A fast-forward happens when the receiving branch has not moved. Suppose `main` is at C2 and `feature` has two commits on top of it:

```text
C1 <- C2   main
        \
         C3 <- C4   feature
```

Switch to `main` and merge:

```text
$ git switch main
$ git merge feature
Updating 1a2b3c4..5d6e7f8
Fast-forward
 greeting.txt | 1 +
 1 file changed, 1 insertion(+)
```

`main` now points to C4. No merge commit was created, and the history stays linear.

A true merge happens when both branches have moved:

```text
C1 <- C2 <- C5   main
        \
         C3 <- C4   feature
```

```text
$ git merge feature
Merge made by the 'ort' strategy.
 greeting.txt | 1 +
 1 file changed, 1 insertion(+)
```

Git creates a merge commit with two parents: C5 from `main` and C4 from `feature`. The graph now shows both lines joining:

```text
C1 <- C2 <- C5 <- M   main
        \        /
         C3 <- C4   feature
```

`M` is the merge commit. Its first parent is the branch you were on; its second parent is the branch you merged. `git log --oneline --graph --decorate` draws the shape.

## Why conflicts happen

A merge compares three versions of the project: the common ancestor of the two branches, the current branch, and the branch being merged. The common ancestor is the base. The current branch is "ours". The branch being merged is "theirs".

For each region of each file, Git asks whether only one side changed it. If only one side changed it, Git takes that change. If both sides changed the same region in the same way, the result is unambiguous. If both sides changed the same region differently, Git cannot choose. It stops and marks a conflict.

A conflict is about overlapping edits, not about which branch is newer or which commit came first. Two branches can edit different files, or different parts of the same file, and merge without a conflict. The trouble starts when the changes touch the same lines or adjacent lines that the merge algorithm cannot separate cleanly.

Git writes both versions into the conflicted file and records the unmerged path in the index. The merge is paused, not finished. You decide the final content, stage it, and commit the result.

## A conflict records both versions

![Three boxes show the base version, the current branch version, and the merged branch version. Below them, a file contains both edits separated by conflict markers: seven less-than signs and HEAD, the current branch text, seven equals signs, the other branch text, and seven greater-than signs and the branch name.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/05-merging-and-conflicts/media/blocks/conflict-markers/conflict-markers.svg)

Git writes both versions into the file between markers. You edit the file to the result you want, remove the markers, stage the file, and commit.

## Resolving a conflict

You are on `main` and merge `feature`. Both branches changed the greeting in `greeting.txt`:

```text
$ git merge feature
Auto-merging greeting.txt
CONFLICT (content): Merge conflict in greeting.txt
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` lists the file under "Unmerged paths":

```text
Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   greeting.txt
```

Open `greeting.txt`. Git has written both versions into it:

```text
<<<<<<< HEAD
Hello from main
=======
Hello from feature
>>>>>>> feature
```

Edit the file to the content you actually want, and remove all three marker lines. For example:

```text
Hello from main and feature
```

Stage the resolved file and commit:

```bash
git add greeting.txt
git commit
```

Git opens an editor with a prepared merge message. Save it, or pass `-m` to supply your own. The merge commit now has two parents.

`git log --oneline --graph --decorate` shows the join. If you decide the merge was a mistake before committing, `git merge --abort` returns the branch to its pre-merge state.

## Inspect and abort a merge

| Command | What it does |
| --- | --- |
| `git status` | List the unmerged paths and the merge state |
| `git diff` | Show the conflict hunks in the working tree |
| `git restore --ours <file>` | Take the current branch's version of a conflicted file |
| `git restore --theirs <file>` | Take the merged branch's version of a conflicted file |
| `git merge --abort` | Stop the merge and restore the pre-merge state |
| `git merge --continue` | Continue after you have resolved and staged the conflicts |

`git merge --abort` works only while a merge is in progress. It restores the working tree and index to the state before the merge started. Uncommitted work that existed before the merge is preserved; changes made while resolving are discarded.

`git restore --ours` and `--theirs` take a whole file from one side. That is useful when one side's version is clearly correct, but it drops the other side's changes to that file. Read the diff before using them. The older spelling is `git checkout --ours` and `git checkout --theirs`.

After you stage the resolved files, `git merge --continue` finishes the merge. It is equivalent to `git commit` in this state, but it checks that no unmerged paths remain.

## Resolving without understanding

A conflict is a question, not a mess to clear. Deleting the marker lines without deciding the content produces a file that compiles or parses but silently drops one side's change.

- Do not commit while marker lines remain. Search the file for `<<<<<<<`, `=======`, and `>>>>>>>` before staging it.
- Do not take "ours" or "theirs" for a whole file unless you have read both versions. The side you discard may contain the fix.
- Do not assume a clean merge is a correct merge. Git checks lines, not meaning. Run the tests or build after resolving.
- Do not resolve by copying a file from one branch without checking what the other branch changed. That is the same as choosing a side without reading it.
- If you are unsure, `git merge --abort` and ask. Aborting is cheap; a bad merge commit is not.

The merge commit records the resolution, so the next person sees the result, not the reasoning. Put the reason in the commit message when the resolution is not obvious.

## Which side is ours?

You are on `main` and run `git merge feature`. A conflict shows:

```text
<<<<<<< HEAD
Hello from main
=======
Hello from feature
>>>>>>> feature
```

Which side is "ours"?

"Ours" is `main`, the branch you are on and merging into. "Theirs" is `feature`, the branch being merged. `HEAD` still points to `main` during the merge, which is why the first marker names `HEAD`.

If you had switched to `feature` and merged `main`, the labels would swap. Read the marker lines instead of assuming that "ours" always means the same branch.

A merge joins two lines of history; a fast-forward moves the label, and a true merge creates a commit with two parents.

A conflict means both sides changed the same region; edit the file, remove the markers, stage it, and commit.
