# Review and Merge at Scale

This chapter explains how teams gate merges when many people and many pull requests share a branch. It uses the GitHub CLI, `gh`, to inspect rules and pull request state. GitHub's website configures the same rules, and other formats of this course may show the web interface.

The examples assume chapters 08 and 17: pull requests, reviews, checks, and issues are already familiar. Rulesets, CODEOWNERS, and merge queues are platform features; they are not Git objects and are not simulated by the Git sandbox.

At scale, a merge is allowed only when policy, review, checks, and the current base all agree; a green check alone is not permission to merge.

## Branch protection and rulesets

Branch protection rules and rulesets are platform policies that apply to branches matching a pattern. They can require pull requests, a number of approvals, review from code owners, passing status checks, a linear history, signed commits, or a merge queue. They can also block force-pushes and branch deletion.

Branch protection is the older mechanism. Rulesets are the newer one: they can target branches and tags, apply at the organization level, run in an evaluate mode before enforcement, and name bypass actors. A repository can have both. GitHub evaluates every applicable rule, so a merge must satisfy the union of them.

A ruleset can also require that a branch be up to date before merging. That closes a gap: a pull request tested against an old base may pass while the same changes fail against the current base. The cost is that every base update can require the author to update the branch and rerun checks.

Rules are not suggestions. If a required review is missing, a required check is failing or pending, or the branch is behind, the platform blocks the merge even when the code looks correct. Administrators may have a bypass, but using it skips the safety the team agreed on.

## Merge gates

![A pull request passes through required review, required checks, and the merge queue before it reaches the protected base branch. A failure at any gate returns the pull request to the author.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/18-review-and-merge-at-scale/media/blocks/merge-gates/merge-gates.svg)

Each gate answers a different question: did a person approve, did the automated checks pass, and does the change still work on the latest base?

## Inspect the rules

| Command | What it does |
| --- | --- |
| `gh ruleset list` | List rulesets that apply to the repository |
| `gh ruleset view` | Show a ruleset's rules |
| `gh ruleset check main` | Show the rules that apply to `main` |
| `gh pr checks --required` | Show only the required checks |
| `gh pr view --json reviewDecision,mergeStateStatus,mergeable` | Show review and merge state |
| `gh pr merge --auto --squash` | Enable auto-merge when requirements are met |

`gh ruleset check` is the quickest way to see why a branch is protected. It reports rules even when the branch does not exist yet, so you can inspect a naming pattern before creating a branch.

`gh pr view --json` turns the pull request state into fields you can read or script. `reviewDecision` reports whether review is required or approved. `mergeStateStatus` reports whether the pull request is clean, blocked, behind, unstable, or has a conflict. `mergeable` reports whether Git can merge it at all.

`--auto` does not bypass the gates. It waits for them. If the branch requires a merge queue, `gh pr merge` adds the pull request to the queue when required checks have passed; otherwise it enables auto-merge and waits.

## CODEOWNERS

A `CODEOWNERS` file maps paths to the people or teams responsible for reviewing them. A line such as `*.js @frontend-team` requests a review from that team when a pull request changes a JavaScript file. The file usually lives at `.github/CODEOWNERS`, with `CODEOWNERS` at the repository root as another supported location.

Patterns use a gitignore-like syntax. `*` matches everything, `docs/` matches that directory, and a later pattern overrides an earlier one. Order matters: the last matching pattern wins. Owners must be users or teams with write access to the repository, or GitHub cannot request their review.

CODEOWNERS does not grant permission and does not block a merge by itself. It only produces a review request. The block comes from a branch protection rule or ruleset that requires review from code owners.

Keep ownership current. A team that no longer exists, a path that moved, or an owner without access produces a request nobody can satisfy. That turns a safety rule into a permanent block.

## Merge queues

A merge queue serializes merges into a busy branch. Instead of merging each pull request directly, the queue builds a temporary merge of the pull request with the latest base and the pull requests ahead of it, then runs the required checks on that result. If the checks pass, the queue merges it. If they fail, the pull request leaves the queue and the author fixes it.

This solves the stale-base problem. Two pull requests can each pass alone and still break when combined. A queue tests the combination that will actually land, one at a time, without making every author rebase against every other author.

A queue is enabled by repository policy, not by a Git command. When it is required, `gh pr merge` adds the pull request to the queue if it is ready, or enables auto-merge if checks are still running. `--admin` can bypass the queue for an administrator, but that defeats the reason the queue exists.

Queue checks can fail for reasons that never appeared on the pull request, such as a semantic conflict with an earlier merge. Re-run the checks after fixing the branch, and re-add the pull request to the queue.

## Merge strategy at scale

Chapter 08 introduced the three merge strategies. At scale, the question is not only which one works, but which one the repository can support consistently.

A squash merge creates one commit per pull request on the base branch. It keeps the base linear and makes each pull request easy to revert. The branch's individual commits disappear from the base history, which is fine when the pull request is the unit of change and the commits were only for development.

A merge commit preserves the branch and records that it was integrated. It is useful for long-lived branches, release integration, and work whose internal commits matter. On a busy base branch, it also adds a merge commit for every pull request, which some teams find noisy.

A rebase merge replays the branch's commits onto the base without a merge commit. It keeps history linear while preserving individual commits. It rewrites the commits, so it is a poor fit for branches other people have based work on, and it can invalidate commit signatures.

Choose one default, document it, and let the platform enforce the allowed methods. A repository that mixes strategies without a reason produces a history that is hard to read and harder to automate. `gh pr merge --squash` fails if the repository does not allow squash merges, so check the policy rather than assuming the flag is enough.

## Review at scale

At scale, review is a queue with limited attention. Small pull requests, clear descriptions, and automated style checks keep that attention on design, correctness, and risk.

A reviewer should read the diff and the tests, not only the green checks. Checks prove what they were written to prove. They do not prove that the change is understandable, that the tests cover the failure mode, or that the design fits the system.

Required approvals can turn into rubber stamps when the same person approves everything. Rotate reviewers, use CODEOWNERS for the areas that need domain knowledge, and ask for a second review when the change is risky. A team that treats approval as a formality has built a queue, not a review.

New commits can invalidate an approval. Many repositories dismiss stale approvals or require review again after a push. If you rewrite a reviewed branch, tell the reviewer what changed and request another look. Do not rely on an approval that was written for different code.

Review latency is a design problem. Open a draft early, keep the description current, and split work that is too large to review in one sitting. A pull request that waits a week for its first comment is usually too big or too vague, not merely unlucky.

## Unblock a pull request

A pull request is open and its checks are green, but it cannot merge. Inspect the state:

```text
$ gh pr view 128 --json reviewDecision,mergeStateStatus,mergeable
{
  "mergeable": "MERGEABLE",
  "mergeStateStatus": "BLOCKED",
  "reviewDecision": "REVIEW_REQUIRED"
}
```

`mergeable` says there is no conflict. `BLOCKED` says a rule is still unsatisfied. `REVIEW_REQUIRED` names one of them.

Check the required checks and the branch rules:

```bash
gh pr checks 128 --required
gh ruleset check main
```

If review is the only missing gate, request a reviewer:

```bash
gh pr edit 128 --add-reviewer ada
```

If the branch is behind the base and the rules require it to be current, update it:

```bash
gh pr update-branch 128
```

If the pull request is still a draft, mark it ready:

```bash
gh pr ready 128
```

When the remaining gates are satisfied, merge or enable auto-merge:

```bash
gh pr merge 128 --squash --auto
```

`--auto` waits for the requirements. It does not skip them. If the repository uses a merge queue, the pull request enters the queue when it is ready.

## Green is not mergeable

A passing check suite means the checks passed. It does not mean the pull request is allowed to merge.

- **Required review is missing.** A green run does not supply an approval.
- **The approval is stale.** A push after approval may dismiss it, depending on policy.
- **A code owner has not reviewed.** CODEOWNERS can add a required review that is easy to miss.
- **The branch is behind or conflicted.** Some rules require the branch to be current, and a conflict blocks the merge even when checks pass.
- **The pull request is a draft.** Drafts are visible and testable but not ready to merge.
- **The merge queue rejected it.** Queue checks run against a different base and can fail where the pull request passed alone.
- **A required check is pending or was skipped.** "All checks green" may refer to every check, not the required set. Use `gh pr checks --required`.

`gh pr merge --admin` can bypass some rules for an administrator. It is not a fix for a blocked pull request; it is a decision to skip the team's safety policy. Use it only when the policy explicitly allows it and the reason is recorded.

If the merge is blocked, read the state instead of retrying the button. `gh pr view --json reviewDecision,mergeStateStatus,mergeable` and `gh ruleset check` usually name the missing gate.

## Why is merge disabled when checks pass?

`gh pr checks 128 --required` is green, and `gh pr view` reports `"mergeable": "MERGEABLE"`, yet the merge is blocked. What else can block it?

`mergeable` only means Git can combine the branches without a conflict. It does not mean policy allows the merge. A blocked state can come from a missing review, a stale approval, a code-owner review, a draft state, a branch that is behind, or a required merge queue.

Read the review state and the rules:

```bash
gh pr view 128 --json reviewDecision,mergeStateStatus,mergeable
gh ruleset check main
```

`reviewDecision: REVIEW_REQUIRED` means an approval is still needed. `mergeStateStatus: BEHIND` means the base moved and the rules require an update. `BLOCKED` with an approved review often points at a code-owner rule or another required check that is not in the list you inspected.

Fix the missing gate, then merge or enable auto-merge. Do not treat an administrator bypass as a diagnosis.

Rulesets and branch protection combine reviews, checks, freshness, and queues into a merge policy that a green check alone cannot satisfy.

CODEOWNERS requests domain review, a merge queue tests the combination that will land, and one documented merge strategy keeps history consistent.
