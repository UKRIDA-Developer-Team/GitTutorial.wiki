# Version Control and the Git Model

You need a terminal where you can run commands, and Git installed on your computer. Check the installation with:

```bash
git --version
```

If the command is not found, install Git from [git-scm.com/downloads](https://git-scm.com/downloads). If `cd`, `ls`, and `dir` are unfamiliar, work through the shell course first.

You do not need a GitHub account for this chapter. Git is the version control tool; GitHub is a hosting service for Git repositories. You will set your Git name and email in a later chapter, before your first commit.

Version control is a recorded history of a project's snapshots, so you can compare versions, restore an earlier one, and see who changed what and why.

## A project without history

Imagine you are writing a report in a folder called `reports`. On Monday you save `report.docx`. On Tuesday you rewrite the introduction, save again, and the Monday version is gone. On Wednesday a colleague asks for the paragraph you deleted. You have no copy, no record of when it disappeared, and no way to tell which sentences changed.

This is the everyday problem version control solves. Without a record, a project has only its current state. The current state cannot answer:

- What did this file look like last week?
- Who removed the budget table, and when?
- Which of `report-final.docx` and `report-final-v2.docx` is current?
- What exactly changed between the version sent to the client and the version we have now?

File copies appear to preserve history, but they preserve copies, not history. A copy records what a file looked like, not why it changed, who changed it, or what else changed at the same time. As more people work and more files change, the copies multiply and the answers get harder.

A version control system replaces the pile of copies with one history. Each recorded version is a snapshot with a message and an author, and the tool can compare any two versions.

## From file copies to distributed history

Version control did not begin with Git. It evolved through several generations, each shaped by the way teams worked.

**Local tools.** The first systems, such as SCCS in the 1970s and RCS in the 1980s, tracked one file at a time on one machine. They were useful for a single developer, but they had no shared project history and no support for a team.

**Centralized systems.** CVS in the 1990s and Subversion in the 2000s put one history on a server. Each developer checked out files, edited them, and committed back. This made collaboration possible. It also made the server a single point of failure and required a network connection for most operations. Branching was often slow, and merging was painful.

**Distributed systems.** Git and Mercurial appeared in the mid-2000s. Each clone contains the full history, so committing, comparing, and branching happen locally. A server is still useful for sharing and backup, but it is no longer the only copy of the history. This is the model Git uses.

**Hosted platforms.** GitHub, GitLab, and Bitbucket added accounts, pull requests, issues, and automation on top of Git repositories. They made collaboration around Git convenient, and they are a major reason Git spread beyond early adopters.

Each generation solved a limit of the previous one. Centralized systems made shared history possible; distributed systems made that history local and fast; hosting platforms made collaboration visible.

## Four generations of version control

![A timeline with four stages: local file tools such as RCS, centralized servers such as CVS and Subversion, distributed systems such as Git and Mercurial, and hosted collaboration platforms such as GitHub and GitLab.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/00-version-control-basics/media/blocks/history-timeline/history-timeline.svg)

The history moved from single-machine tools to a shared server, then to full local copies of the history, and finally to hosted platforms built around those copies.

## What a version control system records

A version control system answers a narrow but powerful question: what did the project look like at each recorded point, and how did it get here?

For each version, it records two things. The first is the content: the state of every tracked file. The second is metadata: who made the version, when, what message describes it, and which version came before it. Git calls a recorded version a commit.

The parent link is what turns separate versions into a history. A commit that points to its parent, which points to its parent, forms a chain back to the first commit. That chain is the project's history.

The content and the metadata serve different purposes. Content lets you restore a file or compare two states. Metadata lets you search for a change, attribute it, and understand intent. A version without a message is still restorable; a version without content is not.

Because the history is built from the recorded versions themselves, it does not drift out of date the way a separate changelog can. If a change was never recorded, though, no tool can recover it. Version control records what you commit.

## A repository holds the history

A repository is the database that holds a project's recorded history and its metadata. In Git, a repository is usually the hidden `.git` directory inside the project folder. The folder you work in is the working tree; `.git` is the history.

The distinction matters. Deleting `.git` deletes the history, even though your files remain. Copying the folder without `.git` copies the current files but none of the commits. Committing adds to `.git`, and `git log` reads from it.

A repository can be local or remote, and the two are copies of the same history. `git clone` creates a new local repository from a remote one, including its commits. A repository can hold one project and thousands of commits.

The repository also stores references to commits, including branches and tags, plus configuration and the index, which is a staging area for the next commit. The working tree is the part you edit; the repository is the part that remembers.

## Snapshots, not deltas

Older version control systems often stored a file's first version and then a chain of changes, called deltas. To rebuild version 50, the system started at version 1 and applied 49 changes in order. Storage was small, but reading an old version could be slow, and a damaged delta could break every later version.

Git takes a different conceptual approach: each commit records a snapshot of the whole project at that moment. The snapshot is the project state, not a list of lines that changed. If a file did not change between two commits, Git does not need to store another full copy; it reuses the existing content and points both snapshots at it.

This is why the snapshot model is not as wasteful as it sounds. Git stores file contents under a hash of their content, so identical files are stored once. It also compresses objects into packfiles, which are packed bundles of many objects. The result is that a commit behaves like a complete project state while the storage stays compact.

The practical difference is that you do not have to replay a chain of patches to understand what the project looked like at a commit. Git calculates a diff when you ask for one, such as with `git diff` or `git show`.

## Rebuilding a version from deltas

Suppose a project has 200 versions and five files. Between version 1 and version 200, one file changes in each version.

In a delta-based system, reading version 200 means starting from version 1 and applying 199 changes. If one delta is missing or corrupt, the later versions may be unreadable. The storage is small, but access depends on the whole chain.

In Git, version 200 is a snapshot that points to the current content of each file. Reading it does not require replaying versions 2 through 199. Git may need to decompress or reconstruct objects, but it does not replay the edit history. To see what changed, Git compares snapshot 200 with snapshot 199 and calculates the diff on demand.

The same idea applies when you move between versions. Git updates the working tree to the target snapshot instead of replaying a series of changes.

The tradeoff is real but small. Snapshots can use more space than a tight chain of deltas, which is why Git deduplicates and packs objects. In exchange, every commit is directly readable, and history operations do not depend on a fragile chain.

## Delta chains and snapshots

![A delta-based history stores a base file and a chain of changes. A snapshot history stores each commit as a complete project state and calculates differences between snapshots.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/00-version-control-basics/media/blocks/delta-vs-snapshot/delta-vs-snapshot.svg)

A delta-based history stores changes between versions. A snapshot history stores each version as a complete project state, then computes differences when needed.

## Why Git became the standard

Git was created in 2005 by Linus Torvalds to manage the Linux kernel. The kernel project had been using a proprietary tool, BitKeeper, and when that arrangement ended, the project needed a replacement that could handle thousands of contributors and a very large history. Git was built for that scale and released as free software.

Several design choices made it spread:

- **Local operations.** Commits, diffs, and branches work without a network connection, because each clone has the full history. This made Git fast and usable on unreliable connections.
- **Cheap branching and merging.** Creating a branch takes almost no time or space, and merging is a first-class operation rather than an afterthought.
- **Integrity.** Content is addressed by a hash, so corruption and accidental changes are detectable.
- **Open source and portability.** Git runs on every major platform and can be extended and embedded.

Hosting platforms amplified the effect. GitHub launched in 2008 and made it easy to publish a repository, open a pull request, and collaborate. Other platforms followed. Once projects, employers, and open source communities standardized on Git, using it became the path of least resistance.

Git is not the only good version control system, but it is the one most teams can assume. That assumption is a network effect: the tool is valuable partly because other people use it.

## Git is not GitHub

Git is a version control tool that runs on your computer. GitHub is a company and website that hosts Git repositories and adds collaboration features such as issues, pull requests, and actions.

You can use Git without GitHub. A repository on your laptop, a self-hosted server, GitLab, or Bitbucket all work without GitHub. You can also browse and edit files on GitHub, but the underlying history is still Git.

Do not treat the names as interchangeable, and do not assume GitHub is a backup. A local repository with no remote exists in one place. A GitHub repository is a copy that can be deleted, made private, or become unavailable. Keep another copy if the history matters.

## Does Git still matter?

If newer version control systems exist, why learn Git?

Because Git remains the public default. Most open source projects accept contributions through Git repositories, most employers expect familiarity with it, and most code hosting and CI tools speak Git. Learning Git gives you access to that ecosystem.

The model also transfers. Commits, snapshots, branching, and remotes are the vocabulary that newer systems either keep or deliberately replace. Understanding the model makes the alternatives easier to learn, not harder.

Git has real criticisms: its command-line interface is inconsistent, merge conflicts can be painful, and very large monorepos stress its design. Those criticisms are worth knowing. They explain why alternatives exist, not why Git has disappeared.

## What comes after Git?

Several systems are trying to improve on Git, especially for very large repositories and for workflows built around many small changes.

- [Sapling](https://sapling-scm.com/docs/introduction) is a Git-compatible client developed at Meta. It emphasizes usability and scale, and it can work with existing Git repositories. Its client and server are designed for monorepos with millions of files. The tradeoff is that its workflow and tooling differ from standard Git, and adoption outside Meta is limited.
- [Jujutsu](https://docs.jj-vcs.dev/latest/) is a Git-compatible version control system built around changes rather than commits. It is designed to make editing history and working with branches more fluid. Its model is powerful but unfamiliar, and it is young compared with Git.
- **Scion** is Anthropic's in-house version control system. Anthropic has described migrating its monorepo from Git to Scion, which is built around a central server and is not publicly available. Read [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) for the design rationale. It is evidence that Git's design has limits at extreme scale, not a tool most teams can adopt today.

These tools show that Git's model is not the end of the story. For most teams and public projects, however, Git remains the shared default, and the alternatives are usually chosen for a specific scale or workflow problem.

A Git commit records a snapshot of the project, not just a list of changed lines.

Git can record and inspect history without a server; GitHub is one optional place to host a copy.
