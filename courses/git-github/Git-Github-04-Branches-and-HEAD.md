# Branches and HEAD

A branch is a movable label you create, switch, and delete, and switching moves `HEAD` and updates the files in your working tree.

## Switching changes the working tree

Switching to a branch moves `HEAD` to that branch and updates the index and working tree to match the branch's commit. The commits themselves do not move. If `main` points to one snapshot and `feature` points to another, switching changes which snapshot you see on disk.

Git carries uncommitted changes across a switch when it can. If a local edit would be overwritten by the target branch's version of the same file, Git refuses the switch and leaves you where you were. That refusal is a safety check, not an error to work around. Commit the work, stash it, or discard it before switching.

`git switch` is the modern command for changing branches. `git checkout` still works and can also check out commits and files, which is why its behavior is easy to confuse. Prefer `git switch` for branches and `git restore` for files.

Switching also updates the index. A staged change that does not conflict with the target branch can remain staged after the switch, which can be surprising. Check `git status` after switching when you have work in progress.

## Switching branches updates the working tree

![Before switching, HEAD points to feature and the working tree matches the feature commit. After git switch main, HEAD points to main and the working tree matches the main commit. Both branch labels still point to their commits.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/04-branches-and-head/media/blocks/switching-branches/switching-branches.svg)

The commits stay in place. `HEAD` moves to the target branch, and Git checks out that branch's snapshot into the working tree.

## Create, switch, and list branches

| Command | What it does |
| --- | --- |
| `git branch` | List local branches; the current one is marked with `*` |
| `git branch <name>` | Create a branch at the current commit without switching to it |
| `git switch <name>` | Switch to an existing branch |
| `git switch -c <name>` | Create a branch and switch to it in one step |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -vv` | List branches with their upstream and ahead/behind counts |

`git switch -c` is the usual way to start work. It creates the label at the current commit and moves `HEAD` to it, so the next commit advances the new branch instead of the old one.

Creating a branch writes a reference; it does not copy files or commits. The working tree does not change until you switch to a branch with a different snapshot.

## A feature branch in practice

Start on `main` with a clean working tree and create a branch:

```bash
git switch -c add-greeting
```

Edit a file and commit on the new branch:

```bash
echo "Hello, world" > greeting.txt
git add greeting.txt
git commit -m "Add greeting"
```

Switch back to `main`:

```bash
git switch main
```

`git log --oneline` now shows only the commits on `main`; the greeting commit is not there. The commit still exists on `add-greeting`. Show both lines of history with:

```bash
git log --oneline --graph --all --decorate
```

The `--all` flag includes every branch, and `--decorate` shows the labels. Switching back to `add-greeting` restores the file that the branch's commit contains.

Deleting the branch later removes the label, not the commit, as long as another reference still reaches it.

## Inspect branch state

| Command | What it does |
| --- | --- |
| `git branch --merged` | List branches whose commits are already reachable from the current branch |
| `git branch --no-merged` | List branches with commits not yet in the current branch |
| `git branch --contains <commit>` | List branches that contain a given commit |
| `git log --oneline --graph --all --decorate` | Show the commit graph with branch and tag labels |

`git branch --merged` is a safe starting point before deleting branches. A branch listed there has no commits that the current branch lacks, so deleting its label loses nothing. `--no-merged` lists branches with work you would lose from the current line of history.

`--contains` answers the reverse question: which branches include this commit? It is useful after a merge, when you want to know where a change landed.

## Rename and delete branches

| Command | What it does |
| --- | --- |
| `git branch -m <new-name>` | Rename the current branch |
| `git branch -m <old-name> <new-name>` | Rename another branch |
| `git branch -d <name>` | Delete a branch that is merged into the current branch |
| `git branch -D <name>` | Delete a branch even if it has unmerged commits |

`-d` refuses to delete a branch whose commits are not reachable from the current branch. That protection is deliberate: it stops you from removing the only label on work you have not merged. `-D` overrides the check and deletes the label anyway. The commits are not erased immediately; they remain reachable through the reflog, another branch, or a tag until garbage collection removes them.

You cannot delete the branch you are on. Switch to another branch first, or rename the current one.

Deleting a branch locally does not delete it on a remote. Remote branch deletion is covered with remotes.

## Switching with uncommitted changes

Git tries to carry uncommitted changes across a switch. That is convenient when the changes do not overlap the target branch, and it is a trap when they do.

- If an edit would be overwritten by the target branch's version of the same file, Git refuses the switch and leaves you on the current branch. Read the message; it names the file that is in the way.
- Staged changes can remain staged after a switch. The index is not automatically reset to the target branch.
- Untracked files can block a switch if the target branch tracks a file at the same path. Git will not overwrite an untracked file.
- A switch can leave you with a mixture of two branches in the working tree when the files do not overlap. Check `git status` before you continue.

Commit the work, stash it, or discard it before switching when you are unsure. A clean switch is easier to reason about than a rescued one.

## Detached HEAD without fear

A detached `HEAD` means `HEAD` points directly to a commit instead of a branch. You get there with `git switch --detach <commit>`, or by checking out a commit hash or tag. `git status` reports `HEAD detached at <hash>`.

In this state you can inspect files, build, test, and even commit. A new commit is created normally, but no branch label moves to it. If you switch away without creating a branch, the commit is reachable only through the reflog, the local record of where `HEAD` and branches have pointed. It is not lost immediately, but it is easy to lose track of.

To keep work made in a detached state, create a branch before switching away:

```bash
git switch -c rescue
```

That creates a label at the current commit and attaches `HEAD` to it. If you already switched away, find the commit with `git reflog` and create a branch at its hash:

```bash
git branch rescue <hash>
```

To leave without keeping anything, switch back to a branch with `git switch main` or `git switch -`.

## How do you keep a commit from a detached HEAD?

You run `git switch --detach HEAD~2`, make a commit, and then run `git switch main`. What happens to the new commit, and how do you keep it?

The commit still exists, but no branch points to it. `main` does not include it, and `git log` on `main` will not show it. It is reachable through the reflog for a while.

Find it with `git reflog`, then create a branch at its hash:

```bash
git reflog
git branch rescue <hash>
```

If you are still detached when you notice, `git switch -c rescue` creates the branch at the current commit in one step. Do that before switching away; it is simpler than recovering afterward.

`git switch -c` creates a branch, `git switch` moves between branches, and `git branch -d` removes a merged label without deleting its commits.

A detached `HEAD` is a temporary position; create a branch before switching away to keep new commits.
