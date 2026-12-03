# Undo and Recovery

Undo is a choice between adding a correcting commit, moving a branch, and restoring a file; the right tool depends on what you want to change.

## Choose the undo

Undo is not one command. Git records history, so "undo" can mean adding a correcting commit, moving a branch label, restoring a file, or finding a commit that no label points to anymore. The right choice depends on what you want to change and who already has the history.

Ask four questions:

- **Is the commit already shared?** Use `git revert`. It adds a new commit that reverses the change, so nobody else's history has to change.
- **Is the commit only local?** Use `git reset`. It moves your branch label to another commit. You choose whether the index and working tree follow.
- **Did you only change a file or the index?** Use `git restore`. It replaces a file from another state or unstages a change without moving history.
- **Did you lose a commit?** Use `git reflog` to find it, then create a branch or reset to it.

`git stash` is a related tool, but it shelves uncommitted work rather than undoing a commit. It is covered with the other history operations.

The dividing line is shared history. Revert adds; reset rewrites. Once a commit is pushed and someone may have pulled it, rewriting is a collaboration problem, not just a local edit.

## Choosing an undo

![A decision map. For a shared commit, git revert adds a correcting commit. For a local commit, git reset moves the branch. For a file or the index, git restore changes a file. For a lost commit, git reflog finds the hash.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/06-undo-and-recovery/media/blocks/undo-decision-map/undo-decision-map.svg)

Shared history is the dividing line: revert adds a commit, while reset rewrites a local branch.

## Revert a shared commit

| Command | What it does |
| --- | --- |
| `git revert <commit>` | Create a new commit that reverses the named commit |
| `git revert --no-commit <commit>` | Apply the reversal to the index and working tree without committing |
| `git revert -m 1 <merge-commit>` | Revert a merge commit relative to its first parent |
| `git revert --continue` | Continue a revert after resolving a conflict |
| `git revert --abort` | Stop a revert and restore the pre-revert state |

`git revert` does not delete or rewrite the original commit. It reads the change that commit introduced and applies the opposite change as a new commit. That is why it is safe for history other people already have.

A revert can conflict, just like a merge, if later commits changed the same lines. Resolve the conflict, stage the file, and run `git revert --continue`. To back out, `git revert --abort`.

Reverting a merge commit needs `-m` because the commit has two parents. `-m 1` treats the first parent, usually the branch you merged into, as the mainline. Reverting a merge is uncommon; read the history before choosing the parent.

## Undoing a pushed change

A commit that changed the request timeout from 60 seconds to 30 seconds is already on `main` and pushed. The new value breaks a slow endpoint. You want the old value back without rewriting shared history.

Find the commit:

```text
$ git log --oneline
9c1d2e3 Change timeout to 30s
4b5a6f7 Add retry logic
1a2b3c4 Initial commit
```

Revert it:

```text
$ git revert 9c1d2e3
[main 7f8e9d0] Revert "Change timeout to 30s"
 1 file changed, 1 insertion(+), 1 deletion(-)
```

The new commit restores 60 seconds. Push it:

```bash
git push
```

History now contains both the change and its reversal. That is the point: anyone who already pulled the original commit gets the correction without their history being rewritten. The commit message records what was undone, and `git show 7f8e9d0` shows the reversal.

## Reset modes

| Command | Branch label | Index | Working tree |
| --- | --- | --- | --- |
| `git reset --soft <commit>` | Moves | Keeps | Keeps |
| `git reset <commit>` | Moves | Resets | Keeps |
| `git reset --hard <commit>` | Moves | Resets | Overwrites |

`git reset` moves the current branch label to the named commit. It does not create a commit, and it does not touch other branches.

The mode decides what happens to the index and working tree:

- `--soft` leaves both alone. The changes between the old and new commit appear as staged changes, ready to recommit differently.
- The default, `--mixed`, resets the index but leaves the working tree. The changes appear as unstaged edits.
- `--hard` resets both. Tracked files in the working tree are overwritten to match the target commit, and uncommitted changes to those files are lost.

Use reset on local history you have not shared. If you only want to unstage a file, `git restore --staged <file>` is clearer and does not move the branch.

## Hard reset discards work

`git reset --hard` overwrites tracked files in the working tree. Uncommitted edits to those files are gone, and the reflog cannot bring them back because they were never committed.

- It does not remove untracked files. Those stay until you delete them or run `git clean`, which is even more destructive.
- It does not recover commits. It moves the branch and rewrites files. The reflog can recover commits, not edits that were never recorded.
- It rewrites the branch. If the branch is shared, a hard reset makes your history diverge from everyone else's.
- It is not the way to unstage. Use `git restore --staged <file>` for that.
- It is not the way to discard one file's edits. Use `git restore <file>` for that.

If you want to keep the changes while moving the branch, use `--soft` or `--mixed`. If you want to undo a shared commit, use `git revert`. Reach for `--hard` only when you are sure the working tree has nothing you need.

## The reflog finds lost commits

The reflog is a local record of where `HEAD` and branch references have pointed. Every commit, switch, merge, rebase, and reset adds an entry. It is the safety net behind operations that move labels.

```text
$ git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
d4e5f6a HEAD@{1}: commit: Add greeting
9c8b7a6 HEAD@{2}: commit: Add README
```

Read it from the bottom up. `HEAD@{1}` was the commit before the reset; `HEAD@{0}` is where `HEAD` points now. The hash on the left is the commit that the entry recorded.

`git reflog` shows `HEAD`'s history. `git reflog show main` shows one branch's history. The reflog is local: it is not pushed, and another clone has its own. Entries expire after a period set by Git's configuration, so it is a recovery window, not permanent storage.

The reflog can recover commits that lost their labels. It cannot recover uncommitted changes, because those were never commits.

## Recovering a commit after a hard reset

You commit work, then run `git reset --hard HEAD~1` and watch the commit disappear from `git log`. The commit is still in the reflog.

```text
$ git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
d4e5f6a HEAD@{1}: commit: Add greeting
```

`d4e5f6a` is the commit you moved away from. You have two ways to keep it.

Create a branch at the commit, leaving your current branch where it is:

```bash
git switch -c rescue d4e5f6a
```

Or move the current branch back to it:

```bash
git reset --hard d4e5f6a
```

The first option is safer when you are unsure. It preserves the commit without changing the branch you were on, and you can merge or inspect it later. The second option restores the branch to the lost commit but discards any working-tree changes made since the reset.

Use the full or abbreviated hash from the reflog. `HEAD@{1}` also works as a name, but it moves as new entries are added, so a hash is clearer in notes and commands.

## Restore files and amend a commit

| Command | What it does |
| --- | --- |
| `git restore <file>` | Replace the working-tree file with the index version |
| `git restore --staged <file>` | Unstage a change, keeping the working-tree version |
| `git restore --source=<commit> <file>` | Restore a file from a specific commit |
| `git commit --amend` | Replace the last commit with a new one |
| `git commit --amend --no-edit` | Amend without changing the message |

`git restore` works on files and the index, not on history. `git restore <file>` discards unstaged edits to that file. `git restore --staged <file>` removes the file from the index but leaves the working-tree content alone, which is the modern way to unstage.

`git commit --amend` replaces the last commit. Stage the missing change first, then amend. The replacement has a new hash because the content changed. Amend only a commit you have not pushed, or one you can safely force-push. Rewriting a pushed commit makes everyone else's copy diverge. Changing an older commit is a rebase task.

## Which undo fits?

You commit a fix, push it, and then discover it breaks the build. Which undo do you use?

`git revert <commit>`. The commit is already shared, so rewriting it with reset would make your history diverge from anyone who pulled it. Revert adds a new commit that reverses the change, and you push that. The original commit stays in history, which is the honest record of what happened.

If the commit were still local and unpushed, `git reset` could move the branch instead. The question is not "which command undoes a commit?" but "who already has this commit?"

Revert adds a correcting commit to shared history; reset moves a local branch and can discard the index or working tree.

The reflog is a local trail of where HEAD and branches pointed; it can recover commits, not uncommitted edits.
