# 18. More topics: secrets, signed commits, tidy history, stacked PRs and merge queues

## Keep secrets and junk out of the repo

A `.gitignore` file lists files Git should never track. Add it before your first commit:

```text
# dependencies and build output
node_modules/
.next/
dist/

# secrets and local settings
.env
.env.*
!.env.example

# system files
.DS_Store
```

- Commit a `.env.example` with the names of the settings but no real values.
- Turn on secret scanning and push protection if your plan offers them ([Guide 13](13-team-setup.md)).

**If you committed a password or key by mistake:** change the password or key at once, because it is already exposed. Removing it in a new commit is not enough, because it stays in the history. To remove it from the history too, use a tool such as `git filter-repo`, then ask everyone to clone the repo again.

## Signed commits

A signed commit proves that the commit really came from you. GitHub shows a **Verified** badge next to it. Some repos require signed commits with a branch rule ([Guide 6](06-protecting-branches.md)).

The simplest way is to sign with your SSH key:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true      # sign every commit
```

Then on GitHub, open **Settings > SSH and GPG keys > New SSH key**, choose **Signing Key** as the key type, and paste the same public key.

## Tidy your commits before review

While you work, you may make messy commits like "wip" or "fix typo". You can clean them up before you ask for review. Only do this on your own branch, and before others build on it.

**Squash or reword the last few commits:**

```bash
git rebase -i HEAD~3
```

An editor opens with one line per commit. Change `pick` to:

- `reword` (or `r`) to change the message,
- `squash` (or `s`) to join the commit into the one above it,
- `fixup` (or `f`) to join it and throw away its message.

Save and close the editor. Then push with `git push --force-with-lease`.

**Fix an older commit later:**

```bash
git commit --fixup <commit-sha>           # make a fix commit for that commit
git rebase -i --autosquash origin/main    # Git puts the fix in the right place
```

If your team uses squash and merge, messy commits matter less, because the PR becomes one commit on `main`.

## Stacked PRs

Sometimes a big change is easier to review as a chain of small PRs, where each one builds on the one before. These are called stacked PRs.

1. PR A: branch `feat/login-api` into `main`.
2. PR B: branch `feat/login-page`, created from `feat/login-api`, with **base** set to `feat/login-api`.

Reviewers see only the new changes in each PR.

When PR A is merged and its branch is deleted, GitHub changes the base of PR B to `main` by itself. If PR A was squash merged, rebase PR B so it does not show PR A's old commits again. This uses your local copy of `feat/login-api`, so do not delete it before this step:

```bash
git fetch origin
git rebase --onto origin/main feat/login-api feat/login-page
git push --force-with-lease
```

Keep stacks short, two or three PRs. Long stacks are hard to keep up to date.

## Merge queue

In a busy repo, many PRs are ready at the same time. Each one passed its checks alone, but together they may break `main`. A merge queue fixes this: when you click **Merge when ready**, GitHub adds the PR to a queue, tests it together with the PRs ahead of it, and merges it only if the checks still pass.

- Turn it on with the **Require merge queue** branch rule ([Guide 6](06-protecting-branches.md)).
- Your CI workflow must also run on the `merge_group` event:

```yaml
on:
  pull_request:
  merge_group:
```

Merge queues are available for repos owned by an organization: public repos on any plan, and private repos on GitHub Enterprise Cloud.
