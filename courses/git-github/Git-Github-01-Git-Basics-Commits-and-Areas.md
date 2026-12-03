# Git Basics: Commits and Areas

A commit is a snapshot of your project that you choose to record, with a message explaining why it exists.

## What a commit contains

A commit records the state of every tracked file at one moment. That state is stored as a tree: a directory-like structure of file names, file contents, and subdirectories. The commit points to the tree, not to your working folder.

A commit also contains:

- **A parent.** The previous commit, so history forms a chain. The first commit in a repository has no parent and is called the root commit. A merge commit has two or more parents.
- **An author.** The name, email, and timestamp of the person who wrote the change.
- **A committer.** The person who applied it, with a timestamp. For a normal local commit, author and committer are the same. Rebasing or applying someone else's patch can make them differ.
- **A message.** The explanation of why the change exists.
- **A hash.** A long identifier derived from the commit's contents. Change the message, the author, or a file, and the hash changes.

The hash is why history is hard to alter silently. Each commit's hash includes its parent's hash, so rewriting an old commit changes every later hash. Git can detect that the chain no longer matches.

The author name and email are part of the commit itself, not just your local settings. Git uses the name and email from your configuration when it creates a commit.

## The parts of a commit

![A commit object with a tree, a parent commit, author and committer metadata, a message, and a hash. The tree points to the project snapshot; the parent points to the previous commit.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/01-git-basics-commits/media/blocks/commit-anatomy/commit-anatomy.svg)

A commit ties a project snapshot to its place in history. The tree holds the snapshot, the parent links it to the previous commit, and the hash identifies the whole object.

## The three areas

Git keeps three related things:

- The **working tree** is the set of files you see and edit in your project folder. It includes tracked and untracked files.
- The **index**, also called the staging area, is the selection of changes that the next commit will record. It is a real file inside `.git`, not just a concept.
- The **repository** is the stored history of commits, also inside `.git`.

When you change a file, the working tree differs from the index and from the last commit. When you stage a change, you copy that version into the index. When you commit, Git records the index as a new snapshot.

The index is the part that surprises people. It means you can edit five files but commit only two, or edit a file again after staging it and commit the earlier staged version. It also means a commit is a deliberate selection, not a photograph of whatever happened to be on disk.

`git status` compares these three places. It tells you what differs between the working tree and the index, and between the index and the last commit.

## Working tree, index, and repository

![Three boxes labeled working tree, index, and repository. Editing changes the working tree; git add copies a selected version into the index; git commit records the index as a new commit in the repository.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/01-git-basics-commits/media/blocks/three-areas-diagram/three-areas.svg)

A change moves from the working tree into the index when you stage it, and from the index into the repository when you commit it. Editing the working tree again does not change what is already staged.

## How Git compares the areas

Git can compare three snapshots: the working tree, the index, and the last commit. `git status` reports the first two comparisons.

- Between the working tree and the index: changes you have made but not staged. These appear under "Changes not staged for commit."
- Between the index and the last commit: changes you have staged for the next commit. These appear under "Changes to be committed."
- Between the working tree and the last commit: the total change since the last commit. This is what `git diff HEAD` shows.

Because each comparison is separate, the same file can appear in more than one list. A file can be staged with one content and modified again in the working tree, so it differs from the index and from the commit in different ways.

A new repository has no last commit, so the comparison against "the last commit" uses an empty tree. Every staged file appears as a new file.

## A change moves through the areas

Start with a tracked file, `app.js`, that matches the last commit.

1. Edit `app.js` in the working tree. `git status` reports `modified: app.js` under "Changes not staged for commit." The index still holds the committed version.
2. Run `git add app.js`. The edited version is copied into the index. Status reports `modified: app.js` under "Changes to be committed."
3. Edit `app.js` again. The working tree now has a newer version, but the index keeps the staged one. Status shows the file in both sections.
4. Run `git commit -m "Update greeting"`. The commit records the staged version. The newer edit remains in the working tree, still unstaged.

Each step changes one area. The commit is the version from step 2, not the version from step 3. This is why the order of `git add` and further edits matters.

At step 3, `git diff` shows only the newer edit, because it compares the working tree with the index. `git diff --staged` shows the staged version, because it compares the index with the last commit. Running both makes the split visible.

## The status cycle

Git describes a file's changes with four useful states:

- **Untracked:** the file is not in the last commit and has not been staged.
- **Modified:** a tracked file has changed in the working tree.
- **Staged:** the current version of a change is in the index and will be in the next commit.
- **Committed:** the change is recorded in a commit.

These describe changes, not permanent labels on a file. A file can be committed, then modified, then staged again. A tracked file is one Git already knows about from a commit or the index; staging a new file starts tracking it.

| From | Action | To |
| --- | --- | --- |
| Untracked | `git add` | Staged |
| Modified | `git add` | Staged |
| Staged | `git commit` | Committed |
| Committed | edit | Modified |
| Staged | edit again | Staged and modified |
| Modified | `git restore <file>` | Back to the index version |
| Staged | `git restore --staged <file>` | Back to the last committed version in the index |

`git status` reports which states your files are in. It does not change them. `git restore <file>` discards working-tree edits, while `git restore --staged <file>` removes a change from the index without touching the file.

## Reading status output

After you add a new file to a new repository, `git status` may show:

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
```

`No commits yet` means the repository exists but has no history. `Untracked files` lists files Git sees but does not yet follow.

After `git add README.md`, status changes:

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.md
```

The file is now in the index. The `new file` label means it has no previous version in a commit.

If you edit `README.md` again without staging it, status shows it twice:

```text
Changes to be committed:
	new file:   README.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md
```

The staged line is the version that will be committed. The unstaged line is the newer edit in the working tree.

After the commit, the cycle can repeat. When nothing differs, status says:

```text
On branch main
nothing to commit, working tree clean
```

Clean means the working tree, the index, and the last commit agree.

## Status edge cases

Status output has a few cases that confuse people.

**A deleted file.** Removing a tracked file shows as `deleted: file` under "Changes not staged for commit." `git add file` stages the deletion, so the next commit removes the file from the project. `git restore file` brings it back from the index.

**A renamed file.** Git does not record a rename as an operation. The new tree simply has the new path and not the old one. `git status` and `git log` detect a rename by comparing content, so they may show `renamed: old -> new` when the content is similar enough.

**An ignored file.** A file matching `.gitignore` does not appear in status at all. If it was already tracked, the ignore rule does not apply; it keeps appearing as modified.

**A file in both sections.** A staged file that you edit again appears under both "Changes to be committed" and "Changes not staged for commit." The two sections describe two different versions of the same path.

**A submodule or nested repository.** A submodule is a Git repository recorded inside another repository at a specific commit. Git reports the nested directory as a single entry, not as its files. It records a reference to another repository, not the contents of that repository.

## Which version will be committed?

You stage `README.md`, then edit it again. Which version goes into the next commit?

The version that was in the working tree when you ran `git add`. The newer edit is only in the working tree, so it stays unstaged. To include it, run `git add README.md` again before committing.

This is the index doing its job: it holds the exact content you selected, even after the file on disk moves on.

## A clean status is not a backup

`nothing to commit, working tree clean` means the working tree matches the index and the last commit. It does not mean your work is saved anywhere else.

A clean repository can still be:

- ahead of its remote, with commits that exist only on your machine;
- on a different branch than you expected;
- missing files that were never tracked;
- full of commits that were never pushed.

`git status` is a local comparison. Check the branch name and, when collaboration matters, whether the branch has an upstream and whether it is ahead or behind. A clean status is a statement about three local areas, not about backups or shared history.

## Reading a real commit

`git show` prints a commit's metadata and the diff it introduced. `git cat-file -p` prints the raw commit object, which makes the structure visible:

```text
$ git cat-file -p HEAD
tree 93b1f2c4d5e6a7b8c9d0e1f2a3b4c5d6e7f8a9b0
parent 9fceb029e7b6c1f0f6a3d2b1c0e9f8a7b6c5d4e3
author Ada Lovelace <ada@example.com> 1727356800 +0000
committer Ada Lovelace <ada@example.com> 1727356800 +0000

Add README
```

The `tree` line points to the snapshot, the `parent` line points to the previous commit, and the two identity lines record who wrote and applied the change. The blank line separates the headers from the message.

The hash you see in `git log` is the hash of this object. It is not stored inside the object; Git computes it from the content. That is why any change to the tree, parent, author, or message produces a different hash.

## Staging part of a file

Staging does not have to mean staging a whole file. `git add -p` walks through each change hunk and asks whether to stage it:

```text
$ git add -p app.js
@@ -1,3 +1,4 @@
 function greet(name) {
-  return "Hello, " + name;
+  console.log("debug: greeting", name);
+  return "Hello, " + name;
 }
(1/1) Stage this hunk [y,n,q,a,d,s,e,?]?
```

Answer `y` to stage the hunk, `n` to skip it, or `s` to split it into smaller hunks. The result is an index that contains some of your edits and not others.

This is how you keep a commit focused. You can commit the real change now and leave the debug line in the working tree, then remove it before the next commit. `git diff --staged` shows exactly what you selected.

A commit records the state of the project, with a message and author metadata.

The working tree holds your edits, the index holds the next commit's changes, and the repository holds recorded history.

`git add` copies a version into the index; editing after that does not change what is already staged.
