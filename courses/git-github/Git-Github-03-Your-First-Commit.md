# Your First Commit

`git init` turns a folder into a Git repository, and your first commit starts the history that repository will record.

## Create a repository and inspect it

| Command | What it does |
| --- | --- |
| `git init` | Create a Git repository in the current folder |
| `git status` | Show the current branch and the state of files in the working tree and index |

Run `git init` once in the project folder. It creates a hidden `.git` directory, which is the repository. The folder itself becomes the project's working tree.

`git status` is the command you will run most often. It reports the branch, whether there are commits yet, and which files are untracked, modified, or staged.

## An empty repository

Create a folder, enter it, and initialize it:

```bash
mkdir recipes
cd recipes
git init
```

Git prints something like:

```text
Initialized empty Git repository in /home/you/recipes/.git/
```

List the folder, including hidden entries:

```text
$ ls -a
.  ..  .git
```

The `.git` directory is the repository. `git status` confirms the state:

```text
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

The repository exists, but it has no commits. Git may call the initial branch `main` or `master` depending on your configuration and Git version. The name does not change how commits work. You can set the default for new repositories with `git config --global init.defaultBranch main`, or rename the current branch with `git branch -m main`.

## What git init creates

`git init` creates a `.git` directory and writes a small amount of configuration. The important entries are:

- `HEAD`, a file that names the current branch, for example `ref: refs/heads/main`.
- `config`, repository-local settings such as remotes and branch configuration.
- `objects/`, the content-addressed store for commits, trees, and file contents, keyed by hash.
- `refs/`, where branch and tag labels live.
- `index`, the staging area, created when you first stage something.

The folder around `.git` is the working tree. Git does not track the folder itself; it tracks files inside it. Files outside the repository are invisible to Git.

`git init` is safe to run in an existing folder. It does not delete files or create a commit, and it does not contact a server. The repository is local until you add a remote and push.

## Staging is a selection

Some version control systems save the current state of a file as soon as you tell them to. Git separates choosing from recording. The index is the selection you build for the next commit.

Think of a photo album. The working tree is the folder containing every photo. The index is the set of photos you choose for the next page. The commit is the printed page. You can leave photos out, replace one before printing, or decide that a photo is not ready.

The analogy is not exact: Git records a snapshot of the selected file states, not a physical copy of each file. The useful part is that you choose what goes into a commit instead of saving everything in the working tree at once.

Staging also lets you split work. You can stage one file, one hunk of a file with `git add -p`, or one set of changes, and commit them separately from the rest. A hunk is a contiguous block of changed lines. A commit then tells one coherent story instead of mixing unrelated edits.

## Configure your identity

| Command | What it does |
| --- | --- |
| `git config --global user.name "Your Name"` | Set the author name used in new commits |
| `git config --global user.email "you@example.com"` | Set the author email used in new commits |
| `git config --global init.defaultBranch main` | Use `main` as the initial branch for new repositories |
| `git config --global --list` | Show your global Git configuration |
| `git config --show-origin --get user.email` | Show which file supplies the email value |

`--global` applies to all repositories for your user account. Without it, `git config` writes to the current repository only. A repository-specific value overrides the global one.

Run these commands before your first commit. Git refuses to commit without a name and email, and the values become part of every commit you create.

## Your identity is recorded

Git records the configured name and email in every commit you create. That metadata is part of the commit hash and is published when you push. Use an address you are comfortable making public.

Hosting platforms often provide a no-reply address, such as `12345678+username@users.noreply.github.com` for GitHub. Configure that address if you want to keep your real one private. A pseudonymous name is also acceptable for public work; the email is the part that usually identifies an account.

Configuration has three common scopes: system, global for your user, and local for one repository. A more specific scope overrides a broader one. `git config --show-origin --get user.email` tells you which file supplied the value.

Set the identity before your first commit. Changing it later does not rewrite existing commits; it only affects new ones.

## Stage and commit

| Command | What it does |
| --- | --- |
| `git add README.md` | Stage the current version of a file |
| `git add .` | Stage changes under the current folder |
| `git commit -m "Add README"` | Record the staged changes as a commit |
| `git log --oneline` | List commits, one line each |
| `git diff` | Compare the working tree with the index |
| `git diff --staged` | Compare the index with the last commit |

A commit message should say why the change exists. A short imperative subject such as `Add README` or `Fix login redirect` is easier to scan than `changed stuff`. Staging copies a chosen version into the index; committing records the index as a new snapshot.

`git commit` without `-m` opens your configured editor so you can write a longer message. The first line becomes the subject, and the rest becomes the body.

## From empty folder to first commit

After `git init`, create a file and check status:

```text
$ echo "# Recipes" > README.md
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Stage it and inspect what will be committed:

```text
$ git add README.md
$ git diff --staged
diff --git a/README.md b/README.md
new file mode 100644
index 0000000..1a2b3c4
--- /dev/null
+++ b/README.md
@@ -0,0 +1 @@
+# Recipes
```

Commit:

```text
$ git commit -m "Add README"
[main (root-commit) a1b2c3d] Add README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

Check the result:

```text
$ git log --oneline
a1b2c3d Add README

$ git status
On branch main
nothing to commit, working tree clean
```

The `root-commit` label means this commit has no parent. The hash `a1b2c3d` is shortened; your hash will be different. The working tree is clean because the committed snapshot matches the files on disk.

## Reading commit output

`git commit` prints a compact summary. In `[main (root-commit) a1b2c3d] Add README`:

- `main` is the branch that moved.
- `root-commit` means the commit has no parent.
- `a1b2c3d` is the shortened commit hash.
- `Add README` is the subject line.

The next lines count what changed: one file, one insertion, and the new file's mode. `create mode 100644` means a regular, non-executable file.

`git log --oneline` shows the hash and subject for each commit, newest first. `git log` without `--oneline` adds the author, date, and full message. `git log --stat` adds the changed-file summary, and `git log --patch` adds the diff. `git show HEAD` shows the newest commit and its diff.

The hash is derived from the commit contents. If you amend the message or change a file, the new commit gets a different hash. Do not expect the example hash to match yours.

## Diff before you commit

`git diff` compares the working tree with the index. It shows changes you have not staged. `git diff --staged` compares the index with the last commit. It shows what the next commit will add.

The two commands answer different questions:

- `git diff` — what have I changed since I staged?
- `git diff --staged` — what am I about to commit?
- `git diff HEAD` — what has changed in total since the last commit, staged and unstaged?

On the first commit there is no `HEAD` yet, so `git diff --staged` compares the index with an empty tree. That is why a new file appears as a new file rather than as a modification. `git diff HEAD` needs a commit to compare against, so it fails until the first commit exists.

Reading the diff before committing catches accidental edits, debug prints, and files you did not mean to include. It is a cheaper check than fixing a commit afterward.

## Ignore generated files

A `.gitignore` file lists paths that Git should not track. Put it at the repository root, or in a subfolder for patterns that apply only there.

```gitignore
node_modules/
dist/
.env
*.log
```

Patterns are interpreted relative to the `.gitignore` file's folder. A pattern without a slash also matches at any depth. A trailing slash matches directories only. `*` matches within one path segment, `**` matches across segments, and a leading `!` re-includes a path that an earlier rule excluded.

These entries keep dependency folders, build output, secrets, and logs out of commits. Commit the `.gitignore` file itself so everyone working on the project gets the same rules.

Ignoring a path does not remove a file that Git already tracks. If a file was committed before you added it to `.gitignore`, you must untrack it before the ignore rule takes effect. Also keep a safe example file such as `.env.example` when a project needs to document required settings.

Two other ignore files exist. `.git/info/exclude` holds rules for one repository without committing them, and a global excludes file, configured with `core.excludesFile`, holds rules for all your repositories, such as editor backup files. Use `.gitignore` for rules the whole project should share, and the other two for personal or local rules.

## Reading gitignore patterns

Consider this `.gitignore` at the repository root:

```gitignore
# Dependencies and build output
node_modules/
dist/

# Secrets
.env
.env.local

# Logs, but keep the important one
*.log
!important.log

# Editor files anywhere
**/.idea/
```

- `node_modules/` ignores that directory at any depth.
- `dist/` ignores a directory named `dist` at any depth.
- `.env` and `.env.local` ignore those files at any depth.
- `*.log` ignores log files, and `!important.log` re-includes one of them.
- `**/.idea/` matches an `.idea` directory at any depth.

To check which rule applies, run `git check-ignore -v path`. It prints the matching file, line, and pattern. A path that is already tracked is not affected by these rules.

One ordering rule catches people: you cannot re-include a file if its parent directory is excluded. This does not work:

```gitignore
build/
!build/keep.txt
```

Git never looks inside the excluded directory, so the negation has nothing to match. Exclude the directory's contents instead:

```gitignore
build/*
!build/keep.txt
```

Now the directory itself is not excluded, and the negation can re-include the one file.

## Checking what Git ignores

`git status` hides ignored files, which can make a wrong pattern hard to spot. Two commands help.

`git status --ignored` lists ignored paths alongside the normal status:

```text
$ git status --ignored
On branch main
Ignored files:
  (use "git add -f <file>..." to include in what will be committed)
	node_modules/
	.env
```

`git check-ignore -v path` explains why a path is ignored:

```text
$ git check-ignore -v .env
.gitignore:4:.env	.env
```

The output names the file, line number, and pattern that matched. If a path you expected to be ignored is not listed, the pattern probably does not match, or the file is already tracked. `git add -f path` overrides an ignore rule, but use it deliberately: forcing a generated or secret file into a commit is rarely what you want.

## Staging is not committing

`git add` puts a version into the index. It does not create a commit. Only `git commit` records the index as a new snapshot in the repository.

If you stage a file, edit it again, and commit without staging again, the commit contains the earlier staged version. Check `git status` before committing when you are unsure.

The reverse mistake also happens: assuming that `git commit` includes everything in the working tree. It does not. Untracked files and unstaged edits stay out until you add them.

## First-commit errors

First commits fail for a few predictable reasons.

- **Identity is not set.** Git refuses to commit and asks for `user.name` and `user.email`. Set them before committing.
- **Nothing is staged.** `git commit` says there are no changes added to the commit. Run `git add` first, or use `git commit -a` for tracked files; `-a` does not include new untracked files.
- **The wrong folder.** If `git status` says `not a git repository`, you are outside the repository or `git init` was never run. Check `pwd` and `ls -a`.
- **A secret is staged.** `.gitignore` does not help after `git add`. Unstage the file with `git rm --cached .env` before the first commit, or `git restore --staged .env` after a commit exists. Then add it to `.gitignore`, and rotate the secret if it was already pushed.
- **Generated files are staged.** `node_modules/` and `dist/` can make the first commit enormous. Ignore them before the first `git add .`.

## What goes into the first commit?

You run `git add README.md`, then edit `README.md` again. You also create `notes.txt`, and your `.gitignore` contains `.env`. Then you run `git commit -m "Add README"`.

What does the commit contain?

It contains the version of `README.md` that was staged, not the newer edit. It does not contain `notes.txt`, because that file is untracked. It does not contain `.env`, because `.gitignore` excludes it. To include the newer `README.md`, run `git add README.md` again before committing.

`git init` creates the repository; the first commit starts its history.

`git add` selects changes for the index, and `git commit` records the index.

`.gitignore` keeps dependencies, build output, logs, and secrets out of the repository.
