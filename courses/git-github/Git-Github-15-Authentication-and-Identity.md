# Authentication and Identity

This chapter explains how Git and GitHub decide who you are. It uses the GitHub CLI, `gh`, where a command exists. GitHub's website can perform the same account setup, and other formats of this course may show the web interface.

The examples assume Git and `gh` are installed. Chapter 07 covers remotes and pushing; this chapter explains why a push can fail even when the remote exists and the branch is correct.

Authentication is not the same as permission. A credential proves which account is acting. The repository decides what that account may do.

Authentication proves which account is acting; commit identity labels who wrote a commit, and neither one grants permission by itself.

## Two kinds of identity

A commit carries an author name and email. Git writes them from `user.name` and `user.email` when you commit. Nothing verifies them: anyone can set any value. GitHub may mark a commit as unverified when its author email is not associated with the account, but the commit still exists.

Authentication is separate. It is the credential Git or `gh` presents to a remote to prove which account is acting. A token, an SSH key, or a credential helper supplies that proof. Authentication answers "who is this?"; authorization answers "what may this account do?"

Changing `user.email` does not change your GitHub login. Running `gh auth login` does not set the author of your commits. A working setup needs both: an identity for new commits and a credential for the remote.

Git reads configuration in layers. A repository-local value overrides the global value, which overrides the system value. That lets one machine use a work email in a work repository and a personal email everywhere else.

## Identity and authentication are separate

![A commit carries an author name and email set by git config. A push carries a credential from gh, a token, or an SSH key. GitHub checks the account and its repository permission separately.](https://raw.githubusercontent.com/UKRIDA-Developer-Team/GitTutorial/main/courses/git-github/15-auth-and-identity/media/blocks/identity-and-authentication/identity-and-authentication.svg)

The commit records who wrote the change. The push proves which account is sending it. GitHub evaluates the account's permission after authentication.

## Set your commit identity

| Command | What it does |
| --- | --- |
| `git config --global user.name "Ada Lovelace"` | Set the author name for all repositories |
| `git config --global user.email "ada@example.com"` | Set the author email for all repositories |
| `git config --local user.email "ada@work.example"` | Override the email in the current repository |
| `git config --show-origin --get user.email` | Show the email and the file that sets it |
| `git log -1 --format='%an <%ae>'` | Show the author of the latest commit |

`user.name` is the name written into commits, not your GitHub username. Use the name you want public. The email should be one you control; GitHub associates a commit with an account only when the author email matches an address on that account.

If you do not want your real address in public history, GitHub can provide a no-reply address of the form `ID+username@users.noreply.github.com`. Set it as `user.email` and GitHub will link the commits to your account without exposing your mailbox.

Configuration affects new commits. Existing commits keep the identity they were created with. Rewriting an old commit changes its hash, so correct the setting before you start a branch rather than rewriting history afterward.

## HTTPS and tokens

An HTTPS remote looks like `https://github.com/OWNER/REPO.git`. Git asks for a username and password, but GitHub no longer accepts an account password for Git operations. The password position takes a personal access token (PAT), or a credential helper supplies one for you.

A classic PAT has scopes such as `repo`, `read:org`, and `gist`. A fine-grained PAT is limited to selected repositories and permissions and usually has an expiry. Use the narrowest token that works, and give it an expiry.

Typing a token for every push is impractical. A credential helper stores it in the operating system's keychain, or in a protected file. `gh auth setup-git` configures Git to use `gh` as the helper for authenticated GitHub hosts, so the token that `gh` already stores is reused.

A token in a remote URL, such as `https://TOKEN@github.com/...`, is visible in shell history, process listings, and error output. Keep the token out of the URL and let the helper supply it.

HTTPS works through restrictive networks that block SSH, and it is easy to proxy. The cost is that a token is a bearer secret: anyone who copies it can act as you until it expires or is revoked.

## Authenticate with gh

| Command | What it does |
| --- | --- |
| `gh auth login` | Sign in to a GitHub host and store a credential |
| `gh auth status` | Show the authenticated accounts and token state |
| `gh auth setup-git` | Configure Git to use `gh` as its credential helper |
| `gh auth switch --user USER` | Change the active account for a host |
| `gh auth refresh -s repo` | Add a scope to the current credential |
| `gh auth logout` | Remove stored credentials for a host |

`gh auth login` asks for the host, the preferred Git protocol, and an authentication method. The browser flow stores a token in the system credential store when one is available. Choosing SSH can create or upload a key instead.

`gh auth setup-git` is the bridge between the two tools. It tells Git to ask `gh` for credentials on authenticated hosts, so `git push` and `gh pr create` use the same account. Run it after login if Git still prompts for a password.

`gh auth switch` changes the account used by `gh`. It does not rewrite your commit identity and it does not change the remote URL. Check `gh auth status` after switching, and confirm that the repository's remote points at the account or organization you expect.

## SSH keys

SSH authentication uses a key pair. The private key stays on your machine; the public key is added to your GitHub account. Git proves that you hold the private key without sending it over the network.

Create an Ed25519 key with `ssh-keygen -t ed25519 -C "you@example.com"`. The comment is a label, not a credential. A passphrase encrypts the private key at rest; the SSH agent can hold the unlocked key for a session so you do not retype the passphrase for every push.

Add the contents of the public key, the file ending in `.pub`, to your GitHub account. The private key must never leave your machine or be committed. `gh auth login --git-protocol ssh` can detect an existing key and offer to upload it, or create one when none exists.

Test the connection with `ssh -T git@github.com`. A successful test prints a message that greets your username and says GitHub does not provide shell access. That message is the expected result; it is not an error.

An SSH remote looks like `git@github.com:OWNER/REPO.git`. It uses the same repository and history as the HTTPS URL; only the transport changes. Switch an existing clone with `git remote set-url`.

## Set up an SSH key

| Command | What it does |
| --- | --- |
| `ssh-keygen -t ed25519 -C "you@example.com"` | Create a key pair |
| `eval "$(ssh-agent -s)"` | Start the SSH agent in a Unix shell |
| `ssh-add ~/.ssh/id_ed25519` | Load the private key into the agent |
| `ssh -T git@github.com` | Test authentication with GitHub |
| `git remote set-url origin git@github.com:OWNER/REPO.git` | Switch the remote to SSH |
| `git remote -v` | Show the fetch and push URLs |

`ssh-keygen` writes the private key to `~/.ssh/id_ed25519` and the public key to `~/.ssh/id_ed25519.pub` by default. Upload the public file to GitHub, not the private one. If you choose a different path, use that path with `ssh-add` and in your SSH config.

On Windows, use the OpenSSH client included with Git for Windows and make sure the OpenSSH Authentication Agent service is running. The key usually lives under `%USERPROFILE%\.ssh\`. On macOS, the agent can store the passphrase in the keychain.

If `ssh -T` reports `Permission denied (publickey)`, the agent has no key, the key is not uploaded, or GitHub is matching a different key. Run `ssh-add -l` to see what the agent holds, then test again with `ssh -vT git@github.com` for the negotiation details.

## Switch a clone from HTTPS to SSH

A clone uses HTTPS:

```text
$ git remote -v
origin  https://github.com/team/recipes.git (fetch)
origin  https://github.com/team/recipes.git (push)
```

Test SSH before changing anything:

```text
$ ssh -T git@github.com
Hi ada! You've successfully authenticated, but GitHub does not provide shell access.
```

Switch the remote and fetch:

```bash
git remote set-url origin git@github.com:team/recipes.git
git fetch origin
```

The history, branches, and commits do not change. Only the transport used to reach the same remote changes. `git remote -v` now shows the SSH URL.

If the test fails, fix the key before switching the remote. Otherwise every fetch and push will fail with a public-key error. `gh auth status` checks the `gh` credential, not the SSH key; `ssh -T` is the SSH test.

## Credentials are secrets

A token or private key is a password. Anyone who has it can act as your account within its permissions.

- Never put a token in a remote URL, a commit, an issue, a log line, or a screenshot.
- Avoid `git config --global credential.helper store` on a shared or untrusted machine. It writes credentials in plain text.
- Prefer `gh auth login`, an operating-system keychain, or an SSH agent. Use a passphrase on SSH keys.
- Give tokens the narrowest scope and the shortest expiry that still work. Revoke tokens you no longer use.
- Log out on shared machines with `gh auth logout` and remove keys from the agent with `ssh-add -d`.
- If a token leaks, revoke it first, then rotate it. Removing it from the latest commit is not enough if it remains in history or in a fork.
- Do not disable TLS certificate checks to make a failing connection work. Fix the trust problem instead.

Authentication failures are often permission failures in disguise. Check the account and its access before creating a broader token.

## Why does gh work but git push fail?

`gh pr list` shows pull requests, but `git push` fails:

```text
remote: Permission to team/recipes.git denied to olduser.
fatal: unable to access 'https://github.com/team/recipes.git/': The requested URL returned error: 403
```

Why can one tool reach GitHub while the other cannot?

`gh` and Git can use different credentials. `gh` reads its own stored token. Git reads the credential helper configured for the remote's protocol, which may still hold a token for an old account. The remote may also use HTTPS while you tested SSH, or point at a fork where the current account has no write access.

Check each layer:

```bash
gh auth status
git remote -v
git config --show-origin --get-all credential.helper
ssh -T git@github.com
```

A `401` means the credential was rejected. A `403` means the account authenticated but is not allowed to do that action. Fix the layer that is wrong: run `gh auth setup-git` to connect Git to `gh`, switch to the correct account, update the remote URL, or add the SSH key. Then retry the push.

Commit identity labels history; authentication proves account access; set both deliberately.

HTTPS uses a token and credential helper; SSH uses a key pair; `gh auth setup-git` connects `gh` to Git.
