# Actions and CI

This chapter explains GitHub Actions as a CI system: workflow files in the repository, events that start them, jobs that run on GitHub's runners, and checks that report back to a commit or pull request. It uses the GitHub CLI, `gh`, to run and inspect workflows. GitHub's website shows the same runs, and other formats of this course may show the web interface.

The examples assume a repository with a Node.js project and a working `gh` login. The YAML is content in the repository, not a Git command. The Git sandbox does not execute workflows.

CI is a workflow triggered by a Git event, run on a hosted machine, and reported back as checks on the commit or pull request.

## Workflow anatomy

A workflow is a YAML file in `.github/workflows/`. It has a name, one or more events that trigger it, optional permissions and environment variables, and one or more jobs.

A job runs on a runner: a fresh virtual machine or container provided by GitHub. Jobs are independent by default and can run in parallel. A job contains steps, which run in order. A step either runs a shell command with `run` or uses a reusable action with `uses`.

An action is a packaged unit of work, such as checking out the repository or installing Node.js. Actions can come from GitHub, from a marketplace publisher, or from the same repository. Pin third-party actions to a commit SHA when supply-chain security matters; a tag can move.

The runner starts clean. It does not have your uncommitted files, your local environment variables, or your installed tools unless the workflow puts them there. That is why a workflow checks out the repository and installs dependencies explicitly.

Results become checks attached to the commit or pull request. Branch protection can require those checks before a merge, which is how CI becomes a merge gate.

## From event to check

![A push, pull request, or manual dispatch triggers a workflow file. The workflow runs a job on a runner, the job runs steps, and the result becomes a check on the commit or pull request.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/19-actions-and-ci/media/blocks/workflow-diagram/workflow-diagram.svg)

The event selects the workflow. The workflow selects the runner and steps. The result reports back to the Git object that triggered it.

## A minimal workflow

This workflow runs the test suite on pushes to `main` and on every pull request:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
```

`actions/checkout` copies the repository into the runner's workspace. Without it, the job starts in an empty directory. `actions/setup-node` installs the requested Node.js version and can cache the npm download directory.

`npm ci` installs exactly the versions in `package-lock.json`. It fails when the lockfile and `package.json` disagree, which is useful in CI. `npm test` runs the project's test script.

`permissions: contents: read` gives the workflow token only what it needs to read the repository. A workflow that publishes packages or comments on a pull request needs additional permissions, granted deliberately.

The file must be committed on the branch that triggers the event. A workflow added only to a feature branch will not run for events on the default branch until it is merged.

## Triggers

The `on` key lists the events that start a workflow. The common ones are `push`, `pull_request`, `workflow_dispatch`, and `schedule`.

`push` runs when commits are pushed to a matching branch or tag. `pull_request` runs when a pull request is opened, updated, or reopened against a matching base branch. `workflow_dispatch` adds a manual run button and can accept typed inputs. `schedule` runs on a cron expression in UTC.

Filters narrow the event. `branches`, `branches-ignore`, `paths`, and `paths-ignore` decide whether a push or pull request qualifies. A workflow that runs only when files under `src/` change saves runner time, but it can also skip a check that branch protection expects, leaving a pull request stuck.

`pull_request` runs in the context of the fork or branch that opened the pull request. For a fork, the workflow gets a read-only token and no repository secrets. That is deliberate: untrusted code should not be able to read secrets.

`workflow_dispatch` and `schedule` require the workflow to exist on the default branch. A manual run can still target another branch with `--ref`.

## Run and inspect workflows

| Command | What it does |
| --- | --- |
| `gh workflow list` | List workflows in the repository |
| `gh workflow view ci.yml` | Show a workflow and its recent runs |
| `gh workflow run ci.yml` | Manually start a workflow |
| `gh workflow run ci.yml --ref feature` | Run the workflow on another branch |
| `gh run list` | List recent workflow runs |
| `gh run view` | Show a run's jobs and steps |
| `gh run view --log-failed` | Show logs for failed steps |
| `gh run watch` | Follow a running workflow |
| `gh run rerun --failed` | Rerun only the failed jobs |
| `gh run download` | Download artifacts from a run |

`gh run list` shows the workflow, branch, event, status, and conclusion. `gh run view` drills into jobs and steps; `--log-failed` is usually the fastest way to see the error without reading a successful job's entire log.

`gh run rerun --failed` is for a transient failure, such as a network timeout. It is not a fix for a deterministic failure. If the same step fails again, read the log and reproduce the condition instead of rerunning until it passes.

`gh workflow run` needs `workflow_dispatch` in the workflow file. Without that trigger, the command has nothing to dispatch.

## Jobs, matrix, and artifacts

Jobs are isolated. Each job gets a fresh runner, so files written by one job are gone unless they are uploaded as an artifact or committed. `needs: build` makes a job wait for another job and lets it consume outputs that were passed deliberately.

A matrix runs the same job with different values:

```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        node: [20, 22]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm test
```

This creates two jobs, one for each Node.js version. `fail-fast: false` lets both finish so you see every failure instead of stopping at the first. A matrix multiplies runner time, so keep the combinations meaningful.

Artifacts are files kept after a job finishes, such as test reports, screenshots, or build output. `actions/upload-artifact` stores them; `actions/download-artifact` retrieves them in another job. An artifact is not a commit and does not change the repository. It expires according to the repository's retention setting.

Caching is different from an artifact. A cache speeds up a later run by reusing dependencies or build output when a key matches. A stale or poisoned cache can make a run fail in a way that a clean run does not, so include the lockfile hash in the key.

## Secrets and permissions

`GITHUB_TOKEN` is created for each workflow run. It expires when the run ends and is scoped to the repository. Its permissions are controlled by the `permissions` key, at the workflow or job level. Set the narrowest permissions the job needs; a test job usually needs only `contents: read`.

Repository, organization, and environment secrets are stored encrypted and exposed as `secrets.NAME`. They are not printed in logs by default, but masking is best effort. A secret that is transformed, split, or written to a file can still leak. Never pass a secret to code you do not trust.

Workflows triggered by a pull request from a fork do not receive repository secrets, and their token is read-only. That protects the base repository from untrusted code. A maintainer who wants to run a privileged workflow after reviewing the code needs a deliberate, separate design, not a secret in the pull request workflow.

For cloud deployments, prefer short-lived OpenID Connect credentials over a long-lived cloud key stored as a secret. Grant `id-token: write` only to the job that needs it.

A secret is not a permission. A token with the right secret still fails if its scopes or repository access do not allow the action. Check both the secret and the permission when a workflow gets a `403`.

## pull_request_target runs trusted

`pull_request_target` runs in the context of the base repository. It has the base repository's secrets and a token that may write. It is triggered by pull requests, including pull requests from forks.

That combination is dangerous when the workflow checks out the pull request's code and runs it. The code comes from the contributor; the secrets and token belong to the base repository. A malicious pull request can read the secrets or use the token before anyone reviews the change.

Use `pull_request` to build and test code from a fork. It gets a read-only token and no secrets, which is exactly what untrusted code should have.

If you need `pull_request_target` for metadata work, such as labeling or commenting, do not check out and execute the head branch. If you must inspect the code, treat it as data: read it with restricted permissions, do not run its scripts, and do not expose secrets to it. Grant the smallest `permissions` block that the job needs.

Secret masking is not a security boundary. A workflow that prints a secret can still leak it in a transformed form.

## Debug a failed run

Start with the failing job and step, not the whole log. `gh run view --log-failed` prints the failed steps, and `gh run view` shows which job and step failed. Read the first real error; later errors are often consequences.

Check the environment the runner actually had. The workflow may use a different language version, operating system, working directory, or set of environment variables than your machine. A file that exists locally but is ignored by Git will be missing after checkout. A dependency installed globally on your machine will be missing on a clean runner.

Check permissions and secrets next. A `403` usually means the token lacks a permission or the repository lacks access. A missing secret is empty rather than an error at startup, so the failure may appear later as an authentication error.

Rerun only when the failure looks transient: a network timeout, a registry outage, or a runner that lost its disk. A deterministic failure will fail again. If a rerun passes, note the flaky step so it can be fixed rather than tolerated.

Fix the workflow in a branch and let the pull request run it. Do not debug by pushing directly to a protected branch or by weakening the check that caught the problem.

## Why does it pass locally but fail in CI?

The test suite passes on your machine. The same commit fails in CI. What should you compare?

Compare the environment, not the code first. CI starts from a clean checkout on a fresh runner. Your machine may have uncommitted files, a different language version, globally installed tools, environment variables, credentials, or a case-insensitive filesystem.

Common causes:

- A file is ignored by Git, so it exists locally but not in the checkout.
- `package.json` and the lockfile disagree; `npm ci` refuses to install, while a local `npm install` silently updated the lockfile.
- A test depends on a local service, a port, a timezone, or network access that the runner does not have.
- A secret or environment variable is missing, so authentication fails later in the run.
- A path differs only by letter case, which works on macOS or Windows but fails on Linux.
- Tests share state and pass in one order locally but fail in parallel on the runner.

Reproduce with a clean clone and the same commands the workflow runs. If it still passes, compare the runner image and the workflow's environment. Fix the dependency or the workflow; do not hide the difference by disabling the check.

A workflow listens for events, runs jobs on fresh runners, and reports checks; jobs contain ordered steps and can expand into a matrix.

Grant the smallest token permissions, keep secrets away from untrusted code, and debug from the failed step outward.
