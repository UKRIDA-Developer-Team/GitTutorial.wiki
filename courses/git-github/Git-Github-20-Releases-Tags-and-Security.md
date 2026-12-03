# Releases, Tags, and Security

This chapter explains how a tested commit becomes a published release, and how signing and scanning support that release. It uses the GitHub CLI, `gh`, for releases and Git for tags. GitHub's website performs the same release actions, and other formats of this course may show the web interface.

The examples assume chapters 02, 08, and 19: tags, pull requests, and CI are already familiar. A GitHub Release is a platform object around a Git tag. The Git sandbox practices tags and history; it does not publish releases or run security scans.

A release ties a version number to an immutable tag, notes, assets, and provenance; publishing is a promise that the named commit is the one users will get.

## Semantic versioning

Semantic versioning uses three numbers: `MAJOR.MINOR.PATCH`. For a library or application with a public interface, increment the major version for an incompatible change, the minor version for a backward-compatible feature, and the patch version for a backward-compatible fix.

A pre-release adds a suffix, such as `2.0.0-rc.1`. Build metadata adds a plus suffix, such as `1.4.0+build.5`. Pre-release versions sort before the final release; build metadata does not change precedence. A leading `v` in a tag, as in `v1.4.0`, is a naming convention, not part of the semantic version.

Before `1.0.0`, the public interface is usually considered unstable, and any release may change it. Say so in the notes rather than pretending the stability guarantee exists.

The version is a promise to users. A patch release should not require code changes to upgrade. A minor release should not remove an API. A major release may break things, but the notes must say what breaks and how to migrate.

Choose the version before you tag. The tag names the commit; the version tells users what to expect from it.

## A release wraps a tag

Chapter 02 established that a tag is a fixed label and that an annotated tag carries a message, tagger, and date. A GitHub Release adds platform metadata around that tag: a title, release notes, optional binary assets, and a draft or pre-release state.

The tag is the Git object. The release is the platform record that points at it. Deleting a release does not delete the tag, and deleting a tag can break the release that points at it. Treat both as published artifacts once users depend on them.

A release can be created from an existing tag or can create the tag at publish time. Creating the tag first is safer: you can inspect the exact commit, sign the tag, push it, and verify it before any release notes or assets are attached.

Release notes are for humans. They should describe what changed, what broke, what was fixed, and how to upgrade. A generated list of commits is a starting point, not a substitute for a migration note.

Assets are files attached to the release, such as binaries, packages, or checksums. They are not part of the Git repository and do not change the tag. If an asset is wrong, replace it deliberately and say so; `--clobber` deletes the old asset first.

## Tag and publish

| Command | What it does |
| --- | --- |
| `git tag -a v1.4.0 -m "Release v1.4.0"` | Create an annotated tag on the current commit |
| `git push origin v1.4.0` | Push one tag to the remote |
| `git tag --list` | List local tags |
| `gh release create v1.4.0 --title "v1.4.0" --notes "..."` | Publish a release for the tag |
| `gh release create v1.4.0 --generate-notes` | Generate notes from merged pull requests |
| `gh release create v1.4.0 --draft` | Create the release without publishing it |
| `gh release create v1.4.0 --prerelease` | Mark the release as a pre-release |
| `gh release list` | List releases |
| `gh release view v1.4.0` | Show a release |
| `gh release download v1.4.0` | Download its assets |

`git tag -a` records a message and a tagger. Use the commit that passed CI on the branch you intend to release, not a later commit that happens to be on `main`.

Push the tag explicitly. `git push` pushes branches, not tags by default. `git push --tags` pushes every local tag, including ones you may not intend to publish; naming the tag is safer.

`gh release create` accepts a tag that already exists on the remote. If the tag does not exist, it can create one from the default branch; use `--verify-tag` when you want the command to fail instead of creating a tag silently.

`--draft` is useful for preparing notes and assets before users see them. `--prerelease` marks a release that is not yet the stable version. `--generate-notes` uses GitHub's release notes API, which groups merged pull requests; review and edit the result before publishing.

## The release pipeline

![A tested commit is marked with an annotated tag, the tag is pushed, and a GitHub Release adds notes and assets. Consumers resolve the tag and download the release assets.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/20-releases-tags-and-security/media/blocks/release-pipeline/release-pipeline.svg)

The tag identifies the exact commit. The release adds human-readable notes and downloadable files around it.

## Publish a release

Start from the commit that passed CI:

```bash
git switch main
git pull --ff-only
git log -1 --oneline
```

Create an annotated tag and push it:

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

Create a draft release with generated notes, then review it:

```bash
gh release create v1.4.0 --title "v1.4.0" --generate-notes --draft
gh release view v1.4.0
```

Attach a built binary and its checksum:

```bash
gh release upload v1.4.0 dist/recipes-linux-amd64 dist/recipes-linux-amd64.sha256
```

Publish the draft when the notes and assets are correct:

```bash
gh release edit v1.4.0 --draft=false
```

Verify what users will get:

```bash
gh release download v1.4.0 --pattern "*.sha256"
git show v1.4.0
```

`git show` displays the tag object and the commit it points at. `gh release view` shows the platform record. Both should name the same version and the same commit.

## Signed tags and commits

A signature is cryptographic proof that the person holding a private key created or approved an object. Git can sign tags and commits with GPG or with an SSH key. Signing is not encryption: the commit and its diff remain visible.

A signed annotated tag signs the tag object, which points at a commit. A signed commit signs that commit. Signing a tag does not automatically sign every commit in the history, and signing one commit does not sign the tag that points at it.

Verify locally with `git verify-tag`, `git verify-commit`, or `git log --show-signature`. GitHub shows a `Verified` badge when it can validate the signature against a key associated with the account. The badge means GitHub recognizes the signer; it does not mean the code is correct or safe.

Provenance is strongest when the release tag and the commits it contains are signed, and when branch protection requires signed commits. A signature on a tag that points at an unsigned history proves less than it appears to.

Keep the private key offline or protected by a passphrase. A signature made with a stolen key is still a valid signature.

## Configure signing

| Command | What it does |
| --- | --- |
| `git config --global gpg.format ssh` | Use SSH keys for signing |
| `git config --global user.signingkey ~/.ssh/id_ed25519.pub` | Select the public key |
| `git config --global commit.gpgsign true` | Sign every new commit |
| `git config --global tag.gpgSign true` | Sign annotated tags by default |
| `git tag -s v1.4.0 -m "Release v1.4.0"` | Create a signed tag |
| `git commit -S -m "..."` | Sign one commit |
| `git verify-tag v1.4.0` | Verify a tag's signature |
| `git log --show-signature -1` | Show the latest commit's signature |

For SSH signing, add the public key to GitHub as a signing key. The same key can also be registered for authentication, but the two uses are separate entries. Git 2.34 or newer is needed for SSH signing.

For GPG signing, generate a key, export the public part in ASCII armor, add it to GitHub, and set `user.signingkey` to the key ID. The default `gpg.format` is OpenPGP, so the SSH settings are only for SSH keys.

`commit.gpgsign true` makes every commit depend on the key. If the key is missing or the agent cannot unlock it, the commit fails rather than creating an unsigned commit silently. That is usually the right failure mode for a repository that requires signatures.

Existing commits and tags are not retroactively signed. Re-signing rewrites the object and changes its hash, so do it before publishing, not after users depend on the tag.

## Dependabot

Dependabot watches dependency manifests and lockfiles for updates and known vulnerabilities. A security update opens a pull request when an advisory affects a dependency. A version update opens a pull request on a schedule when a newer version is available.

Configuration lives in `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
```

Each ecosystem has its own name, such as `npm`, `pip`, `bundler`, `cargo`, or `github-actions`. The directory is relative to the repository root. A monorepo can declare several update entries for different directories.

Dependabot pull requests are ordinary pull requests. They run CI, need review, and merge through the same gates. Read the release notes and the diff, especially for a major version. A green test suite does not prove that a breaking dependency change is safe.

Grouping related updates reduces noise. Auto-merge can be reasonable for patch updates with strong tests; it is a poor default for major updates. Dependabot pull requests from the bot have a read-only token and no repository secrets by default, so a workflow that needs secrets may fail until a maintainer handles it.

There is no `gh dependabot` command. The configuration is a file, and the alerts and security settings are platform features.

## Secret and code scanning

Secret scanning looks for credentials in repository content and history, such as tokens, private keys, and cloud access keys. Push protection can block a supported secret before it is pushed. When a secret is found, the alert names the location and the kind of credential.

Revoke the secret first. Removing it from the latest commit does not remove it from earlier commits, forks, clones, caches, or logs. Rotate the credential, then clean the history if the exposure requires it, and tell the people who depend on the old value.

Code scanning runs static analysis on the code, usually through CodeQL or a third-party tool that uploads SARIF results in CI. It reports findings with a location, severity, and rule. Fix the finding or record why it is a false positive; do not dismiss alerts just to make the count zero.

Scanning is detection, not proof of safety. It finds patterns it knows about. A clean scan does not mean the code has no vulnerabilities, and a finding is not always exploitable.

Dependency alerts, secret scanning, and code scanning are separate features with separate alerts. A repository can enable one without the others. Treat each finding as a task with an owner, not as background noise.

## Release and security mistakes

- **Moving a published tag.** A version tag should be immutable. If the release is wrong, publish a new patch version instead of deleting and recreating the tag users already downloaded.
- **Assuming a release protects the tag.** Deleting a GitHub Release does not delete its Git tag. Release immutability, when enabled, protects the tag and assets only after publishing.
- **Using `--clobber` casually.** It deletes an existing asset before uploading the replacement. If the upload fails, the old asset is gone.
- **Publishing from a dirty tree.** Tag the commit that passed CI, not a later local state that includes uncommitted or untested changes.
- **Trusting generated notes alone.** Generated notes list changes; they do not explain breaking changes, migrations, or security fixes.
- **Signing with an unregistered key.** A valid signature that GitHub cannot associate with an account does not earn a verified badge.
- **Auto-merging a major dependency update.** Passing tests do not cover every breaking change.
- **Putting secrets in release assets or logs.** A release is public more often than a repository is. Scan the artifact before uploading it.
- **Pushing every local tag.** `git push --tags` publishes tags you may have created for experiments. Push the release tag by name.

A release is a promise. Make the promise small, tested, and reversible by publishing a new version, not by rewriting the old one.

## Is the leaked secret safe after deletion?

A token was committed in `.env`, then deleted in the next commit and pushed. Is the secret safe now?

No. Git keeps the earlier commit, and the token is still in the repository's history. Anyone who cloned or forked the repository may have it. It may also appear in CI logs, caches, release assets, or a search index.

Revoke the token first. Rotating it makes the exposed value useless, even if the old value remains in history. Then remove the secret from the history if the exposure requires it, force-push the rewritten branches with coordination, and ask collaborators to re-clone or reset. Forks and caches may still hold the old object, which is another reason revocation comes first.

Prevent the next leak with secret scanning, push protection, and a pre-commit check that rejects credentials. Do not rely on deleting the file in a later commit. Git is designed to preserve history, including the history of mistakes.

Choose a semantic version, tag the tested commit, push the tag explicitly, and publish notes and assets that match it.

Sign tags and commits for provenance, let Dependabot propose dependency updates, and revoke leaked secrets before cleaning history.
