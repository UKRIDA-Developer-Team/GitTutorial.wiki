# Capstone: Ship a Feature

This capstone is a guided project, not a new concept. You will ship one small feature in a recipe application from issue to release, using the workflow from the earlier chapters.

The examples use a repository called `team/recipes` and issue 42. Use a practice repository you control, or follow along and adapt the names. You are the author. A teammate reviews the pull request. If you work alone, ask another person or use a second account; do not remove the review requirement just to finish.

The rules are the rules from the course. Work on a branch, not `main`. Keep commits focused and tests passing. Open a pull request that links the issue. Wait for review and green checks. Merge with the team's strategy, then tag the merge commit and publish a release. The capstone is complete when the release exists, the issue is closed, and your local `main` matches `origin/main`.

The Git sandbox can practice the branch, commit, rebase, and tag steps. It cannot create a GitHub issue, review, or release, so those steps need a real practice repository.

Ship one small change from issue to release: plan it, build it on a branch, merge it through review and checks, then tag and publish it.

## The project

The recipe application lets users search recipes by name and ingredient. The feature request is:

> Add a vegetarian filter to recipe search. When the filter is on, results include only recipes marked vegetarian. Existing searches must keep working. Document the option in the README.

The acceptance criteria are concrete:

- The search function accepts a vegetarian option.
- When the option is on, non-vegetarian recipes are excluded.
- When the option is off or omitted, results are unchanged.
- Tests cover both cases.
- The README explains the option.

The change is small enough for one pull request and large enough to need more than one commit. It touches code, tests, and documentation. It has a clear definition of done, which is what makes the issue closable.

You will use the repository's existing test command, `npm test`. If your practice repository uses a different command, substitute it consistently. The Git workflow does not depend on the language.

## The capstone flow

![An issue leads to a branch, commits, a pull request with review and checks, a merge, and a tagged release. The local main branch is synced after the merge.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/21-capstone/media/blocks/capstone-flow/capstone-flow.svg)

Each stage has a gate: the issue defines done, the branch isolates the work, review and checks gate the merge, and the tag names the released commit.

## Milestone 1: plan and branch

| Command | What it does |
| --- | --- |
| `git clone https://github.com/team/recipes.git` | Clone the practice repository |
| `cd recipes` | Enter the repository |
| `git config user.name "Ada Lovelace"` | Set the commit name for this repository |
| `git config user.email "ada@example.com"` | Set the commit email for this repository |
| `git switch main` | Start from the default branch |
| `git pull --ff-only` | Make sure `main` is current |
| `gh issue create --title "..." --body "..."` | Open the feature request |
| `gh issue develop 42 --name add-vegetarian-filter --base main --checkout` | Create and check out the linked branch |

Write the issue with the acceptance criteria from the project brief. The issue is the definition of done, not a place to paste the whole implementation.

`gh issue develop` creates the branch from `main` and links it to the issue. If you prefer to create the branch manually, `git switch -c add-vegetarian-filter` works, but then the issue link comes from the pull request body instead.

Confirm the starting point:

```bash
git status
git log -1 --oneline
```

`git status` should be clean. The latest commit should be the one you pulled from `main`. Do not start the feature on top of uncommitted work from another task.

## Milestone 2: build and commit

Implement the filter and its tests, then inspect the change:

```bash
git status
git diff
```

Stage the code and tests together, because they belong to one logical change:

```bash
git add src/search.js src/search.test.js
git commit -m "Add vegetarian filter to recipe search"
```

Update the README as a separate, focused commit:

```bash
git add README.md
git commit -m "Document vegetarian search filter"
```

Run the test suite before moving on:

```bash
npm test
```

The history should show two clear commits:

```text
$ git log --oneline -3
b7c1e42 Document vegetarian search filter
a91d3f0 Add vegetarian filter to recipe search
5e2c8b1 Update recipe categories
```

A good commit is a coherent change with a message that says what it does. Do not mix a refactor, a dependency upgrade, and the feature in one commit. If a commit is wrong, fix it now with `git commit --amend` or an interactive rebase while the branch is still local.

The feature is not done until the tests pass and the README is accurate. A commit is a checkpoint, not proof of correctness.

## Milestone 3: integrate and resolve

`main` moved while the feature was in progress. Fetch it and replay the branch onto the new base:

```bash
git fetch origin
git switch add-vegetarian-filter
git rebase origin/main
```

The README changed on both sides, so the rebase stops:

```text
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
error: could not apply b7c1e42... Document vegetarian search filter
```

The file contains markers:

```text
<<<<<<< HEAD
## Dietary filters
...
=======
## Vegetarian filter
...
>>>>>>> b7c1e42 (Document vegetarian search filter)
```

During a rebase, `HEAD` is the new base, so the first side is `origin/main`. The second side is your commit being replayed. Keep both sections, remove the marker lines, and stage the file:

```bash
git add README.md
git rebase --continue
```

Run the tests again:

```bash
npm test
```

If the resolution is wrong, `git rebase --abort` returns the branch to its state before the rebase. Do not commit conflict markers, and do not continue until the file makes sense as a whole.

## Milestone 4: review and merge

| Command | What it does |
| --- | --- |
| `git push -u origin add-vegetarian-filter` | Push the branch and set its upstream |
| `gh pr create --base main --head add-vegetarian-filter --title "..." --body "Closes #42"` | Open the pull request and link the issue |
| `gh pr view --comments` | Read the review conversation |
| `gh pr checks --watch` | Wait for CI to finish |
| `gh pr merge --squash --delete-branch` | Squash the branch into `main` and clean up |
| `git switch main` | Return to the base branch |
| `git pull --ff-only` | Sync local `main` with the merge |

A teammate reviews the pull request. If they request changes, make a new commit on the branch and push again. The pull request updates automatically. Reply to the review, then request another look.

Merge only when the review is approved and the required checks pass. Do not use `--admin` to skip a gate, and do not merge with a failing check because the change looks small.

The squash merge creates one commit on `main`. `--delete-branch` removes the remote branch and deletes the local branch when it can. The work stays on `main`; the branch label was only a pointer.

After the merge, local `main` is still behind. Pull before you tag, or you will tag the wrong commit.

## Milestone 5: tag and release

Sync the merged base branch:

```bash
git switch main
git pull --ff-only
git log -1 --oneline
```

The feature is backward compatible, so the version gets a minor bump:

```bash
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin v1.1.0
```

Publish the release from that tag:

```bash
gh release create v1.1.0 --verify-tag --title "v1.1.0" --generate-notes
gh release view v1.1.0
```

`--verify-tag` makes the command fail if the tag is not already on the remote. That prevents a typo from creating a new tag from the default branch. `--generate-notes` produces a starting point; edit the notes if the generated list omits the user-facing change or an upgrade step.

Verify the tag and the commit:

```bash
git show v1.1.0
```

The tag should point at the squash commit that contains the feature. The release should name the same tag. If they disagree, stop and fix the release before announcing it.

The capstone is now shipped: the issue is closed, the pull request is merged, the tag is pushed, and the release exists.

## Capstone pitfalls

- **Working on `main`.** Create the branch before the first edit. A pull request from `main` to `main` has nothing to compare.
- **One giant commit.** Split code, tests, and documentation into coherent commits. A reviewer should be able to follow the change.
- **Skipping tests.** A commit is not done because it compiles. Run the suite before you push.
- **Ignoring review.** A requested change is part of the work, not an obstacle. Push the fix and respond.
- **Merging with red checks.** Green checks are a gate. Do not bypass them with `--admin` to finish faster.
- **Force-pushing a reviewed branch silently.** Rewriting the branch can detach review comments and invalidate approvals. Tell the reviewer what changed.
- **Tagging before the merge.** Tag the commit that is on `main` after the pull request merges, not the feature branch tip.
- **Moving a published tag.** Publish a new patch release instead of rewriting a version users already downloaded.
- **Forgetting to sync.** Local `main` does not move when the platform merges. Pull before tagging.
- **Publishing a secret.** Check the diff, the release assets, and the logs before a public release.

The capstone is not a race. A small, complete feature is a better result than a large, unfinished one.

## Did you ship it?

Run the checklist against the practice repository. If any answer is no, the project is not finished.

- Is the issue linked to the pull request and closed?
- Was the work done on a branch, not `main`?
- Does the history contain focused commits with meaningful messages?
- Did the branch integrate the latest `main` and pass the tests?
- Did a reviewer approve the pull request?
- Did the required checks pass before the merge?
- Is the pull request merged and the branch deleted?
- Does local `main` match `origin/main`?
- Is the tag annotated and pushed?
- Does the release point at that tag, with accurate notes?
- Is the working tree clean?

A yes to all is the definition of done. A release without a merged pull request, or a tag that points at a different commit, is not the same promise. Fix the missing step before calling it shipped.

Plan with an issue, build on a branch, integrate with tests, merge through review and checks, then tag and release the merged commit.
