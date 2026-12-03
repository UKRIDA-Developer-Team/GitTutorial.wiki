# Rebase for Clean History

Rebase replays your commits onto a new base, producing a linear history at the cost of new commit hashes.

## What rebase does

A merge joins two lines of history and keeps both. A rebase takes the commits that are unique to your branch and reapplies them, one by one, on top of another commit. The result is a straight line: your work appears to have started from the new base.

The commits are new. Each replayed commit gets a new hash because its parent changed, even when its changes are identical. The original commits are not deleted immediately; they remain reachable through the reflog and `ORIG_HEAD` until garbage collection.

Rebase is useful when you want a feature branch to sit cleanly on top of the latest `main` before review, or when you want to tidy local commits before sharing them. It is not a way to combine two histories that both need to remain visible; that is what merge is for.

The tradeoff is rewriting. A rebase changes the branch's history, so anyone who already has the old commits will diverge. Rebase your own unpublished work freely; merge shared work, or coordinate before rewriting it.

## Rebase a branch

| Command | What it does |
| --- | --- |
| `git switch feature` | Switch to the branch you want to rebase |
| `git rebase main` | Replay the commits unique to `feature` onto `main` |
| `git rebase --onto main old-base feature` | Replay only the commits after `old-base` onto `main` |
| `git rebase --continue` | Continue after resolving a conflict |
| `git rebase --skip` | Skip the commit that caused the conflict |
| `git rebase --abort` | Stop the rebase and restore the original branch |

You rebase the branch you are on. `git rebase main` finds the common ancestor of `feature` and `main`, takes the commits after that ancestor, and reapplies them on top of `main`. When it finishes, the `feature` label points to the new tip.

`--onto` is for the case where the old base is not the merge base. It takes three pieces: the new base, the old base, and the branch to move. The commits after the old base are replayed onto the new base.

A rebase does not change the branch you rebase onto. `main` stays where it was; only `feature` moves. The old `feature` tip is recorded in `ORIG_HEAD` and the reflog.

## Rebasing a feature branch

`main` has moved since `feature` started:

```text
C1 <- C2 <- C5   main
        \
         C3 <- C4   feature
```

Switch to `feature` and rebase onto `main`:

```text
$ git switch feature
$ git rebase main
Successfully rebased and updated refs/heads/feature.
```

The graph is now linear:

```text
C1 <- C2 <- C5 <- C3' <- C4'   main, feature
```

`C3'` and `C4'` contain the same changes as C3 and C4, but they are new commits with new hashes because their parent is now C5. `main` did not move. `feature` points to the new tip.

`git log --oneline --graph --decorate` shows the result. The old commits are still in the reflog, which is why a rebase is recoverable even though it rewrites history.

## Interactive rebase

`git rebase -i <base>` opens a list of the commits after `<base>` and lets you edit the list before Git replays it. The base is usually a branch or a commit such as `HEAD~3`.

Each line starts with a command:

- `pick` keeps the commit as it is.
- `reword` keeps the change but opens an editor for a new message.
- `edit` stops after applying the commit so you can amend it.
- `squash` combines the commit with the previous one and opens an editor for the combined message.
- `fixup` combines the commit with the previous one and discards its message.
- `drop` removes the commit.

You can reorder the lines, change a command, or delete a line. Git applies the list from top to bottom. A conflict can stop the process at any commit; resolve it, stage the file, and run `git rebase --continue`.

Interactive rebase rewrites the commits it touches, so use it on local work that nobody else has. It is the usual way to clean up a feature branch before opening or updating a pull request.

## Squashing commits creates a new commit

![Before squashing, three commits sit in a row. After an interactive rebase with squash, one new commit replaces them, and its hash is different.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/09-rebase-for-clean-history/media/blocks/squash-commits-diagram/squash-commits-diagram.svg)

Squashing combines the changes and messages of several commits into one. The old commits stay in the reflog; the new commit has a new hash.

## Squashing commits

A feature branch has three commits:

```text
$ git log --oneline
9a0b1c2 Add test
5d6e7f8 Fix typo
1a2b3c4 Add greeting
```

Start an interactive rebase over the last three commits:

```bash
git rebase -i HEAD~3
```

The todo list opens:

```text
pick 1a2b3c4 Add greeting
pick 5d6e7f8 Fix typo
pick 9a0b1c2 Add test
```

Change the second and third lines to `squash`:

```text
pick 1a2b3c4 Add greeting
squash 5d6e7f8 Fix typo
squash 9a0b1c2 Add test
```

Save and close the editor. Git combines the three changes and opens an editor for the combined message. Write a message such as `Add greeting and test`, then save.

The branch now has one commit instead of three:

```text
$ git log --oneline
7c8d9e0 Add greeting and test
```

The new commit has a new hash. The old three are still in the reflog, and `ORIG_HEAD` points to the pre-rebase tip.

## Conflicts during a rebase

A rebase applies commits one at a time, so a conflict can stop it at any commit in the list. Git pauses, marks the conflicted files, and leaves `HEAD` detached at the commit it is rebuilding. The branch label does not move until the rebase finishes.

Resolve the conflict the same way as a merge: edit the file, remove the markers, stage the resolved file, and run `git rebase --continue`. To drop the commit that caused the conflict, run `git rebase --skip`. To stop and return to the original branch, run `git rebase --abort`.

The sides are labeled differently from a merge. During a rebase, "ours" is the new base you are rebasing onto, and "theirs" is the commit being replayed. That is the reverse of a merge, where "ours" is your current branch. Read the marker lines and `git status` instead of assuming.

A rebase can stop more than once. Each stop is a chance to resolve one commit's conflict; `--continue` moves to the next commit in the list.

## Which side is ours during a rebase?

You are rebasing `feature` onto `main`. A conflict shows:

```text
<<<<<<< HEAD
Hello from main
=======
Hello from feature
>>>>>>> 7d1e0ab (Add greeting)
```

Which side is your work?

"Ours" is `main`, the new base you are rebasing onto. "Theirs" is the commit from `feature` being replayed. During a rebase, `HEAD` is detached on the new base, so the first marker names the base, not your branch.

This is the reverse of a merge, where "ours" is the branch you are on. If you are unsure, run `git status` to see the rebase state, or `git rebase --abort` and inspect before trying again.

## Rebasing after you push

A rebase rewrites commits. If the branch is already on a remote and someone else has fetched it, your new history and theirs no longer match. Pushing the rebased branch requires a force-push, which replaces the remote branch instead of adding to it.

- Rebase branches you own and nobody else has based work on.
- Use `git push --force-with-lease` instead of `git push --force`. It refuses if the remote moved since your last fetch, so it will not overwrite commits you have not seen.
- Never force-push `main` or a protected branch.
- If you must rewrite a shared branch, tell everyone who uses it. They will need to reset or rebase their copies.
- Rebasing a pull request branch is usually safe when you are the only author, but it can detach review comments from the lines they were written on. Mention the rewrite when you update the pull request.

The safe default is unchanged: merge shared history, rebase your own unpublished work.

## Recover from a bad rebase

| Command | What it does |
| --- | --- |
| `git rebase --abort` | Stop an in-progress rebase and restore the original branch |
| `git reflog` | Find the pre-rebase tip |
| `git reset --hard ORIG_HEAD` | Move the branch back to the tip before the rebase |
| `git reset --hard HEAD@{n}` | Move the branch to a specific reflog entry |
| `git switch -c rescue <hash>` | Preserve the old tip on a separate branch |

`ORIG_HEAD` is set by rebase, merge, and reset to the previous tip. After a completed rebase, `git reset --hard ORIG_HEAD` is the quickest way back. It rewrites the branch and discards working-tree changes, so commit or stash anything you need first.

`git rebase --abort` only works while the rebase is still in progress. Once it finishes, the branch has already moved; use `ORIG_HEAD` or the reflog.

If you want to keep both the old and new tips, create a branch at the old hash instead of resetting. That preserves the pre-rebase work without moving your current branch.

Rebase replays your commits onto a new base, creating new hashes and a linear history.

Interactive rebase lets you reorder, squash, reword, edit, or drop local commits before sharing them.

`git rebase --abort` stops an in-progress rebase; `ORIG_HEAD` and the reflog recover a finished one.
