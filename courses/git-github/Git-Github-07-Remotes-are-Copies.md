# Remotes are Copies

A remote is another copy of the repository that you synchronize with push, fetch, and pull.

## Clone creates a local copy

`git clone <url>` creates a new local repository from a remote one. It copies the commits and tags, records the remote's branches as remote-tracking branches, adds a remote named `origin`, and checks out the remote's default branch as a local branch.

The clone sets up two related things. `origin/main` is a remote-tracking branch: your local record of where `main` was on `origin` when the clone finished. Your local `main` is a separate branch that starts at the same commit and is configured to track `origin/main`. The names look similar, but they are different refs. You commit to `main`; `origin/main` moves when you fetch or push.

A clone does not copy uncommitted changes or untracked files. It copies recorded history, not the state of someone's working tree. It is also not a backup of your local work: a clone of a remote contains only what has been pushed.

You can clone from a URL, a local path, or a hosting platform's page. The transport changes; the result is the same kind of repository with an `origin` remote.

## Inspect and manage remotes

| Command | What it does |
| --- | --- |
| `git remote -v` | List remotes and their URLs |
| `git remote add <name> <url>` | Add a remote |
| `git remote rename <old> <new>` | Rename a remote |
| `git remote remove <name>` | Remove a remote and its remote-tracking branches |
| `git remote show origin` | Show details, including tracked branches |
| `git remote set-url origin <url>` | Change a remote's URL |

`origin` is a conventional name, not a special one. It is the name Git gives the remote you cloned from, and most tools assume it. A repository can have several remotes; `upstream` is a common second name when you work from a fork.

Adding a remote only records a name and a URL. It does not download anything. Run `git fetch <name>` to bring in that remote's commits and create its remote-tracking branches.

Removing a remote removes the name and its remote-tracking branches from your repository. It does not delete the remote repository, and it does not delete your local branches. If you remove `origin` by mistake, add it again with the same URL.

## Tracking branches

A remote-tracking branch such as `origin/main` is a local ref that records where the remote's `main` was the last time you fetched. You do not commit to it. It moves when `git fetch` downloads new commits, or when `git push` updates the remote.

Your local branch can track a remote-tracking branch. That link is called the upstream. When `main` tracks `origin/main`, `git status` can report whether you are ahead, behind, or both, and `git push` and `git pull` can use the upstream without naming the remote and branch every time.

Set the upstream on the first push:

```bash
git push -u origin main
```

Or set it later:

```bash
git branch --set-upstream-to=origin/main main
```

`git branch -vv` lists each local branch with its upstream and ahead/behind counts. `git status` prints a plain-language version: "Your branch is up to date with 'origin/main'", "ahead of 'origin/main' by 1 commit", or "have diverged".

Tracking is a convenience, not a requirement. You can always name the remote and branch explicitly, such as `git push origin main`. The upstream just makes the common case shorter.

## Ahead and behind

![A commit graph where main and origin/main share three commits, then diverge. main has one commit the remote does not have, marked ahead 1. origin/main has one commit the local branch does not have, marked behind 1.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/07-remotes-are-copies/media/blocks/ahead-and-behind/ahead-and-behind.svg)

Ahead counts commits on your branch that the remote lacks. Behind counts commits on the remote that your branch lacks. Fetch updates `origin/main`; it does not move your `main`.

## Push and set upstream

| Command | What it does |
| --- | --- |
| `git push -u origin main` | Push `main` and set `origin/main` as its upstream |
| `git push` | Push the current branch to its upstream |
| `git push origin main` | Push to a named remote and branch |
| `git push origin --delete <branch>` | Delete a branch on the remote |
| `git push --tags` | Push tags that are not on the remote yet |

`git push` uploads commits that the remote does not have. It does not upload uncommitted changes, untracked files, or local configuration. A push updates a remote branch, so the remote's history must be able to fast-forward to yours; if it cannot, Git rejects the push.

`-u` sets the upstream on the first push. After that, `git push` on the same branch knows where to go. `git push origin main` is the explicit form and works without an upstream.

Deleting a remote branch is separate from deleting a local one. `git push origin --delete feature` removes the branch on the remote; your local `feature` stays until you delete it too.

Tags are not pushed by a normal branch push. Use `git push --tags` for all tags, or `git push --follow-tags` to push annotated tags reachable from the commits you are pushing.

## Fetch and integrate

| Command | What it does |
| --- | --- |
| `git fetch` | Download new commits and update remote-tracking branches |
| `git fetch --prune` | Also remove remote-tracking branches whose remote branch is gone |
| `git pull` | Fetch and integrate into the current branch |
| `git pull --ff-only` | Integrate only if it can fast-forward; otherwise stop |
| `git pull --rebase` | Fetch and rebase local commits onto the remote branch |

`git fetch` is the safe half of synchronization. It downloads commits and moves `origin/main`, but it does not change your local branches or your working tree. After a fetch, you can inspect what arrived with `git log HEAD..origin/main` or `git diff HEAD origin/main`, then decide how to integrate it.

`git pull` is fetch plus integration. By default it merges the remote branch into your current branch; with `pull.rebase` set, it rebases instead. A pull can therefore create a merge commit, start a conflict, or replay your local commits, depending on configuration and history.

`git pull --ff-only` is a useful default when you expect a linear update. It refuses to create a merge commit, so it fails loudly when your branch and the remote have diverged instead of producing a merge you did not ask for.

`git fetch --prune` cleans up remote-tracking branches for branches that were deleted on the remote. Without it, `origin/old-feature` can linger after the remote branch is gone.

## A remote round trip

Clone a repository and make a change:

```bash
git clone https://example.com/team/recipes.git
cd recipes
echo "Tomato soup" > soup.md
git add soup.md
git commit -m "Add soup recipe"
git push
```

A teammate pushes another commit to the same branch. Your next fetch downloads it:

```bash
git fetch
```

Inspect what arrived before integrating:

```bash
git log --oneline HEAD..origin/main
git diff HEAD origin/main
```

`HEAD..origin/main` lists commits reachable from `origin/main` but not from `HEAD`. The diff shows the combined change. If you have no local commits of your own, integrate with a fast-forward:

```bash
git pull --ff-only
```

If you do have local commits, `--ff-only` fails because the branches have diverged. You then choose merge or rebase, as covered with history operations. Fetch first, look, then integrate; that order keeps the decision yours.

`git status` after the fetch reports how far ahead or behind you are, and `git branch -vv` shows the same counts next to the branch name.

## A rejected push is not a broken remote

A push is rejected when the remote branch has commits your branch does not have, or when your branch cannot fast-forward to the remote's tip. The usual message is:

```text
! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart.
```

The remote is protecting history. It will not silently discard commits that someone else pushed. The fix is to integrate, not to force.

- Fetch first, then inspect with `git log HEAD..origin/main`.
- Merge or rebase the remote work into your branch, then push again.
- Do not use `git push --force` on a shared branch. It replaces the remote branch and can drop other people's commits.
- If you rewrote your own unpublished branch and must replace it, `git push --force-with-lease` is safer. It refuses if the remote moved since your last fetch, so it will not overwrite work you have not seen.

Force-pushing is a last resort for a branch only you use. For a shared branch, coordinate before rewriting anything.

## Why was my push rejected?

You commit locally and run `git push`. Git rejects the push and says the remote contains work you do not have locally. What happened, and what should you do?

Someone pushed to the same branch after your last fetch. Your local branch and the remote branch have diverged: each has commits the other lacks. Git will not fast-forward the remote to your branch, because that would drop the other commits.

Fetch, inspect, and integrate:

```bash
git fetch
git log --oneline HEAD..origin/main
git pull --ff-only
```

If `--ff-only` fails, you have local commits of your own. Merge or rebase the remote branch, resolve any conflicts, and push again. Do not force the push; the remote is telling you that someone else's work is there.

A remote is another copy; `git remote -v` shows them, `git push` sends commits, and `git fetch` downloads them.

`origin/main` records where the remote branch was at the last fetch; your local branch tracks it and reports ahead or behind.
