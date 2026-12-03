# Issues and Planning

This chapter explains how GitHub issues record work before, during, and after code. It uses the GitHub CLI, `gh`, where a command exists. GitHub's website can perform the same actions, and other formats of this course may show the web interface.

The examples assume a repository hosted on GitHub and a working `gh` login from chapter 15. An issue is platform metadata, not a Git object; the Git sandbox practices branches and commits, not issue tracking.

An issue is a tracked conversation about work; it records intent, decisions, and state on the platform, while the branch and commits record the change in Git.

## An issue is a tracked conversation

An issue has a title, a description, an author, comments, labels, assignees, a milestone, and a state of open or closed. GitHub stores those fields in its database. They are not commits, refs, or files in your repository.

The issue is where work starts before there is code. It can describe a bug, a feature, a question, or a task. Comments record decisions and constraints that would otherwise live in chat. Links to commits and pull requests connect the discussion to the change, but the link is metadata on both sides, not part of the commit object.

Issues are searchable and can be referenced by number. `#42` in a comment, commit message, or pull request body points at issue 42 in the same repository. A cross-repository reference includes the owner and repository name.

Closing an issue does not delete a branch, revert a commit, or remove a pull request. It changes the issue's state. Reopening it changes the state back. The code and history are separate and remain where they were.

## The issue lifecycle

![An issue moves from open to triage, then to a linked branch and a pull request, then to merge and closed. A dashed reopen path returns from closed to open.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/17-issues-and-planning/media/blocks/issue-lifecycle/issue-lifecycle.svg)

The issue tracks the work from report to merge. The branch, commits, and pull request carry the code; the issue carries the plan and the record of decisions.

## Create and read issues

| Command | What it does |
| --- | --- |
| `gh issue create --title "..." --body "..."` | Open an issue |
| `gh issue create --label bug --assignee @me` | Open an issue with metadata |
| `gh issue list` | List open issues |
| `gh issue list --state all --label bug` | List issues by state and label |
| `gh issue view 42` | Show an issue |
| `gh issue view 42 --comments` | Show the issue and its comments |
| `gh issue comment 42 --body "..."` | Add a comment |

Without `--title` or `--body`, `gh issue create` prompts for them. A useful issue states what happened, what was expected, how to reproduce it, and what would count as done. For a feature, it states the problem and the acceptance criteria rather than only the proposed implementation.

`gh issue list` shows open issues by default. Filters such as `--state`, `--label`, `--assignee`, `--milestone`, and `--search` narrow the list. `gh issue view --comments` reads the discussion without opening a browser.

An issue number is stable within its repository. Use it in conversation and in links; do not confuse it with a commit hash or a pull request number, which are different namespaces.

## Labels, assignees, and milestones

A label categorizes an issue: `bug`, `documentation`, `help wanted`, `blocked`. Labels are shared by the repository, so they make filtering and reporting possible. They do not grant permission and they do not change code.

An assignee is the person expected to do the work. Assigning an issue signals ownership; it does not give the assignee write access. An issue can have several assignees, though one clear owner is usually easier to follow.

A milestone groups issues toward a target, such as a release or a sprint. It is a planning bucket with an optional due date. Closing the milestone does not close its issues automatically.

These fields are only useful when the team agrees on what they mean. A label that everyone applies differently is noise. A milestone with no scope is a date without a plan. Use a small vocabulary, document it, and remove labels that no longer mean anything.

Triage is the act of applying those fields: confirm the report, remove duplicates, ask for missing details, set priority, assign an owner, and decide whether the issue is accepted, deferred, or closed.

## Triage and close

| Command | What it does |
| --- | --- |
| `gh issue edit 42 --add-label bug` | Add a label |
| `gh issue edit 42 --add-assignee @me` | Assign the issue |
| `gh issue edit 42 --milestone v1.2` | Set the milestone |
| `gh issue close 42 --reason completed` | Close as completed |
| `gh issue close 42 --reason "not planned"` | Close without doing the work |
| `gh issue close 42 --duplicate-of 7` | Close as a duplicate |
| `gh issue reopen 42` | Reopen a closed issue |

Closing with a reason preserves the team's intent. `completed` means the work landed. `not planned` means the team decided not to do it. `duplicate` points at the issue that remains open. A closing comment explains the decision when the reason alone is not enough.

Do not close an issue just because a branch exists or a pull request is open. Close it when the work is merged or the team has decided not to proceed. If a pull request uses a closing keyword, the platform closes the issue when the pull request merges.

Reopening is normal when a fix regresses or a decision changes. Add a comment that says why, rather than reopening silently.

## Link a branch to an issue

A branch name can mention an issue, such as `42-fix-install-command`, but the name alone does not create a link. The link is platform metadata.

`gh issue develop 42 --name fix-install-command --base main --checkout` creates a branch from `main`, records it as a linked branch for issue 42, and checks it out. The branch is still an ordinary Git branch; the link is stored by GitHub.

A pull request links to an issue through its body. Write `Closes #42` or `Fixes #42` in the description. When the pull request merges into the default branch, GitHub closes issue 42 and adds a reference to the merge. The same keywords work in a commit message that reaches the default branch.

Use `Related to #42` when the pull request is part of the work but should not close the issue. Use a closing keyword only when the merge really completes the issue. A link that closes too early hides remaining work; a link that never closes leaves the tracker stale.

## From issue to merged fix

Open an issue:

```bash
gh issue create --title "Install command names the wrong package" --body "The README says to install recipes-cli, but the published package is recipe-cli. Steps: follow the install section. Expected: the command works. Actual: package not found."
```

Suppose the issue is number 42. Create a linked branch and check it out:

```bash
gh issue develop 42 --name fix-install-command --base main --checkout
```

Make the change and commit it:

```bash
# edit README.md
git add README.md
git commit -m "Fix install command package name"
```

Push the branch and open a pull request that closes the issue:

```bash
git push -u origin fix-install-command
gh pr create --base main --head fix-install-command --title "Fix install command package name" --body "Closes #42"
```

After review and checks pass, merge:

```bash
gh pr merge --squash --delete-branch
```

The merge closes issue 42 because the pull request body contains `Closes #42`. The issue timeline records the pull request and the merge. The branch can be deleted; the commit remains on `main`.

## Projects are a planning layer

GitHub Projects is a planning view over issues and pull requests. A project can show items in a table, a board, or a roadmap, with custom fields such as priority, size, or target date. The items still live as issues or pull requests; the project organizes them.

A project belongs to a user, an organization, or a repository. It can contain draft issues that have not been promoted to real issues yet. That makes projects useful for early planning, while issues remain the durable record of work.

The `gh project` commands need the `project` scope:

```bash
gh auth refresh -s project
gh project create --owner @me --title "Recipes roadmap"
gh project list --owner @me
```

Planning is not the same as permission. Adding an issue to a project does not assign it, label it, or give anyone access to the repository. Keep the project fields small enough that people actually maintain them; a board that is never updated is worse than no board.

## Issue hygiene

An issue is a message to a future reader who was not in the conversation. Write it so that reader can act.

- A vague title such as "broken" forces everyone to open the issue to learn anything. State the observable problem.
- A bug report without steps, expected behavior, and actual behavior is hard to reproduce. Include versions and a minimal example when they matter.
- Do not paste tokens, passwords, private keys, personal data, or full production logs into an issue. Redact secrets before posting.
- Do not report a security vulnerability in a public issue. Use the repository's security policy or private vulnerability reporting.
- Do not combine unrelated problems in one issue. Split them so each can be assigned, prioritized, and closed on its own.
- Do not close as `not planned` without a reason when the decision is not obvious. The next reader needs to know why.
- Do not use an issue as the only place for a decision that changes the code. Record the decision in the pull request or the documentation too.

Search for an existing issue before opening a new one. A duplicate splits the discussion and hides the people already working on the problem.

## Why didn't the issue close?

A pull request merged, but its issue is still open. The description says `Related to #42`. What went wrong?

`Related to` is a reference, not a closing keyword. GitHub closes an issue only when a closing keyword such as `Closes #42`, `Fixes #42`, or `Resolves #42` appears in the pull request description or in a commit that reaches the default branch.

Other common causes:

- The pull request merged into a branch other than the default branch. Closing keywords take effect on the default branch.
- The issue is in a different repository, so the pull request's keyword may point at a different tracker. Link it explicitly and confirm which issue should close.
- The keyword has a typo, or the number points at a pull request instead of the issue.
- The issue was already closed and then reopened, so the old link no longer applies.

Check the issue timeline and the pull request's linked issues. If the work is complete, edit the pull request body to use `Closes #42` before merging, or close the issue with a comment that points at the merge.

Issues record intent and decisions; branches and commits record the change; closing an issue does not alter Git history.

Use labels, assignees, milestones, and projects to plan; link the branch and pull request; close with a reason.
