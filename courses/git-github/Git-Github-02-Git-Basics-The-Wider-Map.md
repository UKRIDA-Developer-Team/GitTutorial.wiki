# Git Basics: The Wider Map

A branch is a name that points to a commit, and `HEAD` records which branch or commit you are currently on.

## Commits move branch labels

A branch is not a folder or a copy of the project. It is a movable label that points to one commit. In Git, the label is stored as a reference: a small file under `.git/refs/heads/`, or an entry in a packed refs file that Git maintains for compactness, containing a commit hash.

When you commit while that branch is current, Git creates the new commit and moves the branch label forward to it. The previous commit is still there; the branch simply points to the newer one. This is why committing is cheap and why history is a chain of commits rather than a chain of folders.

Creating a branch adds another label at a commit. Both branches can point to the same commit, and they can later move independently as you commit on each one. Deleting a branch removes the label, not the commits it pointed to. If no other label or reference reaches those commits, they become unreachable and are eventually removed by Git's garbage collection, the cleanup process that deletes unreferenced objects.

The commits themselves do not belong to a branch. A branch is a way to name a line of work, not a container that owns commits.

## HEAD marks your position

`HEAD` is Git's name for your current position. Normally `HEAD` points to a branch, and the branch points to a commit. This is an attached `HEAD`. When you switch branches, `HEAD` points to the new branch.

`HEAD` can also point directly to a commit instead of a branch. That is called a detached `HEAD`. You get there with `git switch --detach <commit>` or by checking out a commit hash or tag. It is useful for inspecting an old commit or building from a release. A new commit made there is not attached to a branch unless you create one, so it can become hard to find.

`git status` tells you which state you are in. On a branch, it prints `On branch main`. Detached, it prints `HEAD detached at a1b2c3d`.

`HEAD` is also what many commands mean by "the current commit" or "the current branch." `git log` starts from `HEAD`, and `git commit` moves the branch that `HEAD` points to.

## A detached HEAD

Start on `main` at commit C3 and inspect an older commit:

```bash
git switch --detach C2
```

Git prints a warning that `HEAD` is detached. `git status` now says:

```text
HEAD detached at 2f4a1c9
```

The working tree matches C2. You can build, test, or inspect files without moving `main`.

If you commit while detached, Git creates a commit with `HEAD` pointing directly at it:

```text
$ git commit -m "Try older API"
[detached HEAD 7d1e0ab] Try older API
```

No branch points to `7d1e0ab`. Switching back to `main` leaves that commit reachable only through the reflog, a local log of where branches and `HEAD` have pointed, until it is garbage-collected. To keep it, create a branch there before switching away:

```bash
git switch -c rescue
```

When you are done inspecting, `git switch -` returns to the previous branch.

## Tags are fixed labels

A tag is a label that points to a commit and does not move when new commits are made. Tags are commonly used to mark releases, such as `v1.0.0`.

A lightweight tag is just a name for a commit, stored like a branch label but under `.git/refs/tags/`. An annotated tag is a full object: it stores a message, a tagger, and a date, and it points to the commit. Annotated tags are better for releases because they carry context and can be signed.

Tags are useful because a version number should keep pointing to the exact commit that was released, even after the branch moves on. If `main` continues with new commits, `v1.0.0` still names the release commit. A branch would have moved with the work.

Tags are not branches. You do not commit "on" a tag, and a tag does not advance. To change what a release points to, you delete and recreate the tag, which is a deliberate and visible act.

## Commits, branches, HEAD, and tags

![A commit history with main and feature labels. main points to the newest commit, feature points to an older commit, a tag marks an earlier release, and HEAD points to main.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/02-git-basics-map/media/blocks/commits-branches-head-tags/commits-branches-head-tags.svg)

Branch labels move as work continues. A tag stays on the commit it names. `HEAD` shows which branch is current.

## A branch is not a copy

Creating a branch does not copy your files or duplicate your commits. It adds a label that points at an existing commit. The cost is measured in bytes, not in the size of the project.

The files in your working tree do not change when you create a branch. They change when you switch to a branch whose commit has different contents.

Deleting a branch is also cheap, but it is not a way to delete history. The commits remain reachable through other branches, tags, or the reflog, the local record of where branches and `HEAD` have pointed. They disappear only when nothing references them and garbage collection runs.

## Where does the label move?

Suppose `main` points to commit C2 and `feature` points to C1. `HEAD` points to `feature`. You make a new commit, C3.

Which labels move?

Only `feature` moves, from C1 to C3. `HEAD` still points to `feature`, so it follows that branch to C3. `main` stays at C2.

If `HEAD` had pointed directly at C1 instead, the new commit would have no branch label at all. That is the detached state.

## Following HEAD through a graph

Suppose the history looks like this, where each arrow points to a parent:

```text
A <- B <- C <- D   main
          ^
          feature
```

`HEAD` points to `feature`, so the current commit is C. The working tree matches C, not D.

Now commit twice on `feature`. Git creates E and F, each with a parent, and moves `feature`:

```text
A <- B <- C <- D   main
           \
            E <- F   feature
```

`main` still points to D. Switching to `main` updates the working tree to D. The commits E and F still exist; they are reachable through `feature`.

If you delete `feature` now, E and F become unreachable. They are not deleted immediately, but no branch names them. `git reflog`, which records where branches and `HEAD` have pointed, can usually find them for a while.

The graph is the history. The labels are movable names attached to it.

## Remotes are other copies

A remote is another copy of a repository, usually on a server. Git stores a remote as a name and a URL, and `origin` is the conventional name for the copy you cloned from.

A remote is a full repository, not a folder of files. It has its own commits, branches, and tags. Your local repository keeps remote-tracking branches such as `origin/main`, which record where `main` was on the remote the last time you fetched. They are read-only locally; you do not commit to `origin/main`.

`git fetch` downloads new commits and updates remote-tracking branches without changing your branches or working tree. `git push` uploads your commits to a remote branch. `git pull` fetches and then combines the remote work into your current branch, usually with a merge or a rebase depending on configuration.

A fork is a copy of someone else's repository on a hosting platform. A pull request is a request to merge one branch into another on that platform. Both are collaboration features built around Git repositories; neither is a core Git command.

## Local and remote repositories

![A local repository and a remote repository. git push sends commits to the remote; git fetch downloads commits from it; git pull combines fetch with a merge into the current branch.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/02-git-basics-map/media/blocks/local-and-remote/local-and-remote.svg)

The local repository contains your branches and history. The remote is another copy that you synchronize with push, fetch, and pull.

## Fetch is not pull

`git fetch` and `git pull` are easy to confuse because both contact the remote.

`git fetch` only downloads. It updates your remote-tracking branches, such as `origin/main`, and leaves your local branches and working tree untouched. After a fetch, you can inspect what arrived with `git log HEAD..origin/main`, which lists the commits on `origin/main` that are not in `HEAD`, or with `git diff HEAD origin/main`, then decide how to integrate it.

`git pull` is fetch plus integration. By default it merges the remote branch into your current branch; with `pull.rebase` set, it rebases instead. That means a pull can create a merge commit, start a conflict, or rewrite your local commits, depending on configuration and history.

Fetch is the safer habit when you want to look before you leap. Pull is convenient when you already know you want the remote changes. Neither is a backup: fetching does not copy your work anywhere.

## Merge and rebase combine histories

Merge joins two histories. It creates a merge commit with two parents: one from your branch and one from the branch being merged in. The existing commits keep their identities, so merge preserves the exact history of both lines of work.

If the branch you are merging into has not moved since the other branch split from it, Git can fast-forward instead: it moves that branch label forward to the other branch's commit without creating a merge commit. The result is a straight line, but no record that a branch existed.

Rebase takes the commits from one branch and replays them onto a new base. The replayed commits are new commits with new hashes, even when their changes are the same. Rebase produces a straight line, but it rewrites the branch's history. A conflict can occur at each replayed commit.

A common rule is to merge shared branches and rebase only commits that nobody else is using. Rewriting a branch that others have based work on causes confusion: their copies point to commits that no longer exist in your history, and the next push or pull has to reconcile two versions of the same work.

## A fast-forward merge

Suppose `main` points to C2. You create `feature` at C2, commit C3 and C4 on it, and nobody commits on `main` in the meantime:

```text
C1 <- C2   main
        \
         C3 <- C4   feature
```

`main` has not moved, so merging `feature` into `main` does not need to combine two lines of work. Git moves the `main` label forward to C4:

```text
C1 <- C2 <- C3 <- C4   main, feature
```

This is a fast-forward. No merge commit is created, and the history stays linear. It is the cheapest kind of merge, but it also leaves no record that a branch was merged; the commits simply become part of `main`.

If `main` had moved to C5 while `feature` was being built, the labels would have diverged, and the merge would create a merge commit with two parents instead. The `--no-ff` option forces a merge commit even when a fast-forward is possible, which preserves the branch boundary in history.

## Merge and rebase

![Two diagrams. Merge joins main and feature with a merge commit that has two parents. Rebase replays the feature commits onto the tip of main, creating new commits in a straight line.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/02-git-basics-map/media/blocks/merge-vs-rebase/merge-vs-rebase.svg)

Merge keeps both lines of history and adds a merge commit. Rebase creates new commits on top of a new base.

## Do not rebase shared history

Rebase rewrites commits. If you rebase a branch that other people have pulled, their history and yours diverge. They will see duplicate commits, and merging the two versions can reintroduce changes you thought you had removed.

Treat a branch as shared once it has been pushed and someone else may have based work on it. Rebase your own unpublished branches freely; merge shared ones. If you must rewrite a shared branch, coordinate with everyone who uses it first.

A force-push is often how rewritten history reaches the remote. It replaces the remote branch instead of adding to it, so anyone who based work on the old commits has to recover manually.

## Undo and stash

Git has several ways to undo work, and the correct one depends on what you want to change.

- `git revert` creates a new commit that reverses an earlier commit. It is safe for history that other people already have because it does not rewrite anything. Use it to undo a change that is already shared.
- `git reset` moves the current branch to another commit. `--soft` keeps the index and working tree, `--mixed` resets the index, and `--hard` resets both. It rewrites your local branch, so avoid it on shared history.
- `git restore` restores a file or a staged change from another state. `git restore <file>` discards working-tree edits; `git restore --staged <file>` unstages without touching the file.
- `git stash` saves uncommitted changes and returns the working tree to the last commit. `git stash pop` brings the saved changes back, and `git stash list` shows the stack. Stash is useful when you need a clean working tree without making a commit.

The safe default for shared history is revert. Reset and restore are local tools; use them when you understand which area they change. A hard reset discards uncommitted work, and the reflog, the local record of where branches and `HEAD` have pointed, cannot bring that work back.

## Choosing an undo command

| Goal | Command | Effect |
| --- | --- | --- |
| Undo a shared commit | `git revert <commit>` | Add a new commit that reverses the change |
| Discard unstaged edits to a file | `git restore <file>` | Replace the working-tree version with the index version |
| Unstage a file | `git restore --staged <file>` | Remove the change from the index, keep the file |
| Move the branch and keep changes staged | `git reset --soft <commit>` | Move the branch label only |
| Move the branch and unstage changes | `git reset <commit>` | Move the branch and reset the index |
| Move the branch and discard changes | `git reset --hard <commit>` | Move the branch, reset the index, and overwrite the working tree |
| Shelve uncommitted changes | `git stash push -m "message"` | Save changes and clean the working tree |
| Restore the newest stash | `git stash pop` | Apply the stash and remove it from the stack |

`git revert` is the only way here to undo a shared commit without rewriting history. The reset commands rewrite your local branch, and `--hard` also discards uncommitted work.

## Stashing work to switch branches

You are editing `app.js` when you need to switch branches to fix an urgent bug. The edit is not ready to commit.

```bash
git stash push -m "wip: greeting"
git switch main
# fix the bug and commit it
git switch feature
git stash pop
```

`git stash push` saves the working-tree and index changes and cleans the tree. `git stash pop` applies the newest stash and removes it from the stack. If the files changed on the other branch, the pop can conflict, just like a merge.

`git stash list` shows what is saved. A stash is local to your repository and is easy to forget, so it is a convenience, not a backup. For work you intend to keep, a commit on a temporary branch is more visible.

## Aliases are shortcuts

An alias is a short name for a Git command. For example, this creates `git st` as a shortcut for `git status`:

```bash
git config --global alias.st status
```

Aliases can include options:

```bash
git config --global alias.lg "log --oneline --graph --decorate"
```

An alias does not add new behavior. It only saves typing, and it is stored in your Git configuration rather than in the repository's history. A `--global` alias applies to every repository for your user; a local alias applies to one repository.

Aliases are personal. Do not assume a teammate has the same ones, and do not put an alias in a script that other people will run.

A branch moves with new commits; a tag stays on the commit it marks; `HEAD` shows your current position.

A remote is another copy of the repository; push sends commits, fetch downloads them, and pull combines fetch with integration.

Merge preserves two lines of history, rebase replays commits onto a new base, and undo tools range from safe reverts to history-moving resets.
