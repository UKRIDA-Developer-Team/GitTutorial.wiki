# Pull Requests

This chapter uses the GitHub CLI, `gh`, to work with pull requests. GitHub's website can do the same work, but this text covers only the `gh` commands. Other formats of this course may demonstrate the web interface.

`gh` is a separate tool from Git. Git handles commits, branches, and pushes; `gh` talks to GitHub's API for pull requests, reviews, checks, and merges. Install it from [cli.github.com](https://cli.github.com/) and authenticate once:

```bash
gh auth login
```

The examples assume a repository hosted on GitHub with an `origin` remote and a branch you have pushed. Chapter 07 covers remotes and pushing. Pull requests happen on GitHub, not in the Git sandbox, so the hands-on sandbox practices the Git operations rather than the platform workflow.

A pull request is a GitHub conversation about a branch, not a Git object; it compares two branches and records review before a merge.

## What GitHub actually does

A pull request is a record in GitHub's database, not an object in your Git repository. It names two branches: the base branch, where the merge would land, and the head branch, which contains the proposed work. Both branches live in repositories GitHub knows about.

GitHub uses those refs to show the diff between the merge base and the head, and to list the commits on the head that are not on the base. It stores the title, description, author, comments, reviews, and check results alongside that comparison. None of that metadata is part of the Git history.

The platform also provides the actions around the merge. It can run CI checks, require approvals, block a merge while checks fail, and perform the merge itself. The merge updates the base branch on GitHub using one of three strategies: a merge commit, a squash, or a rebase. Closing a pull request without merging changes nothing in Git; the branches stay where they were.

That is why a pull request can exist only on a hosting platform. Git has no pull request command, and cloning a repository does not clone its pull requests. The pull request is collaboration built around Git refs.

## The pull request lifecycle

![A flow from branch to push to open pull request to review and checks to merge to sync. A loop labeled push more commits returns from review to push.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/08-pull-requests/media/blocks/pull-request-lifecycle/pull-request-lifecycle.svg)

The pull request tracks the head branch. Pushing more commits updates the review automatically; after the merge, sync your local base branch.

## Open a pull request

| Command | What it does |
| --- | --- |
| `gh pr create --base main --head feature --title "..." --body "..."` | Open a pull request from `feature` into `main` |
| `gh pr create --draft` | Open the pull request as a draft |
| `gh pr list` | List open pull requests |
| `gh pr view` | Show the pull request for the current branch |
| `gh pr view --web` | Open the pull request in a browser |

`gh` reads the repository from the `origin` remote of the current directory. `--base` is the branch you want to merge into, and `--head` is the branch with your work. If you omit them, `gh` prompts for the missing values or uses the current branch.

A draft pull request is visible but marked not ready for review. It still runs checks and accepts comments, which makes it useful for early feedback. Mark it ready when the work is complete enough to review.

If you omit `--body`, `gh` asks for the description interactively. A useful description says what changed, why, and how to test it.

## From branch to pull request

Start from an up-to-date `main` and create a branch:

```bash
git switch main
git pull --ff-only
git switch -c add-greeting
```

Make the change and commit it:

```bash
echo "Hello, world" > greeting.txt
git add greeting.txt
git commit -m "Add greeting"
```

Push the branch and open the pull request:

```bash
git push -u origin add-greeting
gh pr create --base main --head add-greeting --title "Add greeting" --body "Adds a greeting file and a short test."
```

`gh` prints the pull request URL:

```text
https://github.com/team/recipes/pull/42
```

The branch stays on the remote; the pull request tracks it. Pushing more commits to `add-greeting` updates the pull request automatically. There is no separate "update the PR" command for code changes.

## What reviewers see

A reviewer sees the pull request's diff, its commits, its checks, and the conversation. They can comment on a line, approve the change, or request changes. Those actions are stored on the platform; they are not commits.

Review is about the branch, not a frozen snapshot. When you push another commit, the diff and the commit list update. A comment on a line may become outdated if the line changes, which is why reviewers often re-read the diff after an update.

Small, focused pull requests are easier to review and faster to merge. A pull request that mixes a refactor, a feature, and a formatting pass hides the change that matters. If the work is large, split it into a sequence of pull requests or keep the first one behind a draft until the shape is clear.

The description is part of the review. Say what changed, why, and how to test it. Link the issue it addresses if there is one. A reviewer who has to reconstruct the intent from the diff will be slower and less accurate.

## Review and update a pull request

| Command | What it does |
| --- | --- |
| `gh pr checkout <number>` | Check out the pull request's branch locally |
| `gh pr view --comments` | Read the pull request conversation |
| `gh pr review --approve` | Approve the pull request |
| `gh pr review --request-changes --body "..."` | Request changes |
| `gh pr review --comment --body "..."` | Leave a review comment |
| `git push` | Update the pull request with new commits |

As the author, you respond to review by changing the branch and pushing. The pull request updates automatically because it tracks the head branch. Reply to comments on the platform, and re-request review when the update is ready.

As a reviewer, `gh pr checkout <number>` fetches the branch and switches to it, so you can run the code locally. `gh pr view --comments` shows the discussion without leaving the terminal. The review commands record an approval, a change request, or a comment on the platform.

GitHub does not let you approve your own pull request. The review commands are for reviewing someone else's work; the author's job is to push updates and answer comments. Resolving a conversation is a platform action, not a code change.

## Checks and merge

| Command | What it does |
| --- | --- |
| `gh pr checks` | Show the CI checks for the pull request |
| `gh pr checks --watch` | Wait for the checks to finish |
| `gh pr merge --merge` | Merge with a merge commit |
| `gh pr merge --squash` | Squash the branch's commits into one |
| `gh pr merge --rebase` | Rebase the branch's commits onto the base |
| `gh pr merge --delete-branch` | Delete the branch after merging |

Checks are CI jobs attached to the pull request. A red check means a job failed; branch protection can block the merge until it passes. `gh pr checks` shows the state, and `--watch` waits for a running job to finish.

The merge strategy changes the base branch's history. A merge commit preserves the branch and adds a commit with two parents. A squash combines the branch's commits into one new commit on the base, which keeps the base linear but drops the individual commits from that history. A rebase replays the branch's commits onto the base without a merge commit.

The platform performs the merge on the base branch. Your local base branch does not move until you switch to it and pull. `--delete-branch` removes the remote branch and deletes the local branch when it can; the merged commits stay reachable from the base branch.

## A pull request is not a Git object

A pull request is metadata on a hosting platform, not part of the repository's history. Cloning the repository does not clone pull requests, comments, reviews, or checks.

- **A pull request is not a backup.** The head branch must be pushed. Commits that exist only on your machine are invisible to GitHub.
- **Closing is not merging.** Closing a pull request without merging changes nothing in Git; the branches stay where they were.
- **Do not do the work directly on `main`.** Create a branch, commit there, and open the pull request from that branch.
- **Do not merge with failing checks** unless the team explicitly allows it. The platform may block it anyway.
- **Do not force-push a reviewed branch without telling reviewers.** It rewrites the commits they commented on and can hide the history they approved.
- **Deleting the branch after merge is cleanup, not data loss.** The merge commit or squashed commit keeps the work on the base branch.

The pull request is a conversation around Git, not a replacement for it. The repository still records the commits; the platform records the review.

## What happens after the merge?

You merge a pull request with `gh pr merge --squash --delete-branch`. What happens to the branch and to your local repository?

GitHub merges the pull request into the base branch and marks it merged. `--delete-branch` removes the remote head branch and deletes the local branch when it can. The pull request and its discussion remain on the platform.

Your local base branch does not move automatically. Switch to it and pull:

```bash
git switch main
git pull --ff-only
```

Because the merge was a squash, `main` receives one new commit containing the branch's combined changes. The branch's individual commits are not on `main`. If you had merged with a merge commit, `main` would contain a merge commit with the branch as its second parent.

The work is preserved either way. What changes is the shape of the history on the base branch.

A pull request compares a head branch to a base branch, collects review and checks, and records the merge on the platform.

Push more commits to update a pull request; merge with a merge commit, squash, or rebase, then sync your local base branch.
