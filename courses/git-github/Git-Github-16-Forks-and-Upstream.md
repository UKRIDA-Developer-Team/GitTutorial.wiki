# Forks and Upstream

This chapter explains forks: separate repositories that let you contribute when you do not have write access to the source. It uses the GitHub CLI, `gh`, where a command exists. GitHub's website can perform the same actions, and other formats of this course may show the web interface.

The examples assume chapters 07 and 08: you can clone, push, and open a pull request. A fork is a platform feature, not a Git command, so the Git sandbox practices the branch and remote operations rather than creating a real fork.

A fork is your own server-side copy of someone else's repository; you push to the fork and open a pull request back to the original.

## Fork or branch

A branch is a ref inside one repository. Everyone with write access pushes branches to the same repository, and a pull request compares two branches there.

A fork is a separate repository under your account or an organization. It starts with the source repository's history, but it has its own branches, issues, and settings. You can push to it without permission from the source. A pull request can then compare a branch in your fork, the head, with a branch in the source repository, the base.

Use a branch when you have write access and the change belongs in the same repository. Use a fork when you do not have write access, when the source is a public project accepting outside contributions, or when you need an independent copy that the source cannot change.

A fork is not a branch and not a clone. The fork lives on the platform. A clone is a local copy of a repository, which may be your fork or the upstream. One fork can have many clones, and one clone can have remotes for both.

## Fork topology

![The upstream repository is copied to a fork under your account. A local clone has origin pointing at the fork and upstream pointing at the source repository. Commits flow from the clone to the fork, and a pull request flows from the fork back to upstream.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/16-forks-and-upstream/media/blocks/fork-topology/fork-topology.svg)

The clone pushes to `origin`, your fork. The fork's pull request targets `upstream`, the source repository.

## Create and clone a fork

| Command | What it does |
| --- | --- |
| `gh repo fork OWNER/REPO --clone` | Fork a repository and clone your fork |
| `gh repo fork --clone` | Fork and clone the repository for the current directory |
| `gh repo fork OWNER/REPO --org TEAM --clone` | Create the fork under an organization |
| `gh repo fork --remote` | Add a remote for the fork to an existing clone |
| `git remote -v` | Show the fetch and push URLs |

`gh repo fork OWNER/REPO --clone` creates the fork under your account, clones it, and sets up two remotes. `origin` points at your fork; `upstream` points at the source repository. The clone's default branch tracks `origin`, so a push goes to your fork.

If you already cloned the source repository and later create a fork, the remote setup depends on the command and the directory. Run `git remote -v` and confirm which URL each name uses before pushing. A remote name is only a local label; `origin` is not automatically your fork in every repository.

A fork starts with the source's commits and branches, not its issues, pull requests, secrets, or settings. Those belong to the platform objects around the repository, and some are deliberately not copied.

## Origin and upstream

A clone made by `gh repo fork --clone` has two remotes. `origin` is your fork, where you have write access. `upstream` is the source repository, where you may have no write access at all.

The names are conventions, not Git features. You can call the remotes anything. The important part is which URL each name points at. `git remote -v` shows the fetch and push URLs, and `git branch -vv` shows which remote branch a local branch tracks.

Fetching `upstream` updates remote-tracking refs such as `upstream/main`. It does not change your local `main` or your working tree. Those refs are read-only records of what the source repository contained at the last fetch.

If you cloned your fork directly, add the source repository yourself:

```bash
git remote add upstream https://github.com/team/recipes.git
git fetch upstream
```

Push branches to `origin`. A push to `upstream` succeeds only if your account has write access there. For an outside contributor, the pull request from the fork is the way to propose a change to upstream.

## Sync a fork

| Command | What it does |
| --- | --- |
| `gh repo sync` | Fast-forward the fork's default branch from its parent |
| `gh repo sync --branch main` | Sync a specific branch |
| `gh repo sync --source OWNER/REPO` | Sync from a source other than the parent |
| `gh repo sync --force` | Hard reset the fork branch to the source |
| `git fetch upstream` | Update the local `upstream/*` refs |
| `git switch main` | Switch to your local default branch |
| `git pull --ff-only` | Update local `main` from `origin` |
| `git rebase upstream/main` | Replay the current branch onto the latest upstream |

`gh repo sync` changes the fork on GitHub, not your local clone. Run it, then switch to your local default branch and pull from `origin` to bring the clone up to date. If the local branch has diverged, the pull fails instead of creating a merge you did not ask for.

`--force` makes the fork branch match the source exactly. It discards commits on the fork branch that are not in the source. Do not use it on a branch that contains work you need, including the head branch of an open pull request.

For a feature branch, fetch upstream and integrate it deliberately. Rebase if the branch is yours and unpublished; merge if it is shared. Then push the updated branch to your fork so the pull request sees the new commits.

## Contribute from a fork

Fork and clone the source repository:

```bash
gh repo fork team/recipes --clone
cd recipes
```

Create a branch from the fork's default branch and make the change:

```bash
git switch -c fix-typo
# edit README.md
git add README.md
git commit -m "Fix install command typo"
```

Push the branch to your fork:

```bash
git push -u origin fix-typo
```

Open the pull request against the source repository. Replace `ada` with your GitHub username:

```bash
gh pr create --repo team/recipes --base main --head ada:fix-typo --title "Fix install command typo" --body "Corrects the package name in the install steps."
```

`--repo` selects the upstream repository, `--base` selects its branch, and `--head` names your fork's branch as `USER:BRANCH`. The pull request now compares your fork's branch with upstream's `main`.

Future commits go to the same branch on `origin` and update the pull request automatically. You do not need write access to `team/recipes`; you need permission to read it and a fork you can write to.

## Stale forks

A fork is a copy, and copies age. The upstream repository keeps moving while your fork stays where it was. A pull request opened from an old fork can be far behind the base branch, which makes conflicts more likely and review harder.

- Sync the default branch before starting new work. Do not branch from a fork's `main` that has not been updated in months.
- Do not develop on the fork's default branch. Create a feature branch so syncing `main` never disturbs your work.
- `gh repo sync --force` rewrites the fork branch. If that branch is the head of an open pull request, reviewers may lose the commits they reviewed.
- A fork does not inherit Actions secrets, repository secrets, or team permissions. A workflow that passes upstream can fail in the fork for reasons unrelated to the code.
- If the upstream repository is deleted or made private, the fork can become detached from its parent. Keep a local clone of anything you need.

The safe habit is simple: sync, branch, commit, push, open the pull request. Repeat the sync before each new contribution rather than reusing an old branch.

## Why does the pull request still conflict after a sync?

You run `gh repo sync` and the fork's `main` is now current. The open pull request still reports conflicts. Why?

`gh repo sync` updated the fork's default branch. The pull request's head branch is a different branch, and it still starts from the old commit. Syncing `main` does not move the feature branch or merge the new upstream work into it.

Bring upstream into the feature branch explicitly:

```bash
git switch fix-typo
git fetch upstream
git rebase upstream/main
# resolve conflicts, then
git push --force-with-lease origin fix-typo
```

A merge works too:

```bash
git merge upstream/main
```

Rebase keeps the branch linear and rewrites its commits, so use `--force-with-lease` and tell reviewers if they already reviewed it. A merge preserves the existing commits and adds a merge commit.

After the push, the pull request recalculates its diff against the base. If conflicts remain, check that the pull request targets the branch you think it does and that the fork is the head repository.

Fork when you lack write access or need an independent copy; branch when the work belongs in the same repository.

Push to `origin`, the fork; sync from `upstream`, the source; open the pull request from the fork's branch to the upstream base.
