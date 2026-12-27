# 18. More topics: secrets, signed commits, tidy history, stacked PRs and merge queues

This guide covers five topics that make your PR work safer and cleaner:

1. Keeping secrets and junk out of the repo
2. Signed commits
3. Tidying your commits before review
4. Stacked PRs
5. Merge queues

You do not need all of them on day one. Start with the first one. It matters for every project.

## 1. Keep secrets and junk out of the repo

### Why it matters

Anything you commit stays in the Git history, even if you delete the file later. If you push a password or an API key, you must treat it as stolen. Bots scan public repos for keys within minutes.

Junk files (like `node_modules/` or build output) also cause problems. They make the repo huge and the diff hard to read.

### Use a `.gitignore` file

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

How to read the patterns:

| Pattern | Meaning |
| --- | --- |
| `node_modules/` | Ignore this folder, wherever it is. |
| `.env` | Ignore this file. |
| `.env.*` | Ignore files like `.env.local` and `.env.production`. |
| `!.env.example` | But do **not** ignore `.env.example`. The `!` makes an exception. |
| `# ...` | A comment. |

- Commit a `.env.example` with the names of the settings but no real values:

```text
DATABASE_URL=
API_KEY=
```

- Turn on secret scanning and push protection if your plan offers them ([Guide 13](13-team-setup.md)).

### Check that a file is ignored

```bash
git check-ignore -v .env
```

Sample output:

```text
.gitignore:7:.env	.env
```

This means line 7 of `.gitignore` ignores `.env`. If the command prints nothing, the file is **not** ignored.

### A file is already tracked

`.gitignore` only works for files Git does not track yet. If you already committed `.env`, adding it to `.gitignore` is not enough. Stop tracking it, but keep it on your computer:

```bash
git rm --cached .env
git commit -m "chore: stop tracking .env"
```

If `.env` holds real secrets and the commit was pushed, also follow the next section.

### If you committed a password or key by mistake

Change the password or key at once, because it is already exposed. Removing it in a new commit is not enough, because it stays in the history.

**Step 1: change the secret.** Make a new key in the service (your database, cloud account, payment provider and so on) and turn off the old one. Do this first, before anything else.

**Step 2: was it pushed?**

- **Not pushed yet:** undo the commit, fix the files, and commit again.

```bash
git reset --soft HEAD~1      # undo the last commit, keep the changes
git restore --staged .env    # take .env out of the commit
echo ".env" >> .gitignore
git add .gitignore
git commit -m "feat: add login page"
```

- **Already pushed:** to remove it from the history too, use a tool such as `git filter-repo`, then ask everyone to clone the repo again. For example, to remove `.env` from every commit:

```bash
git filter-repo --path .env --invert-paths
```

`git filter-repo` is a separate tool that you install first. It rewrites the whole history, so read its docs, make a backup, and tell your team before you run it.

If GitHub push protection is on, it may stop the push for you:

```text
remote: error: GH009: Secrets detected! This push failed.
```

That is a good thing. Remove the secret from the commit and push again.

## 2. Signed commits

### What and why

Anyone can set any name and email in Git. A commit that says it is from you might not be. A **signed** commit proves that the commit really came from you. GitHub shows a **Verified** badge next to it. Some repos require signed commits with a branch rule ([Guide 6](06-protecting-branches.md)).

### Set it up with your SSH key

The simplest way is to sign with your SSH key:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true      # sign every commit
```

Then on GitHub, open **Settings > SSH and GPG keys > New SSH key**, choose **Signing Key** as the key type, and paste the same public key.

You can use the same key for both signing and pushing, but you must add it twice on GitHub: once as an **Authentication Key** and once as a **Signing Key**.

### Check that it works

1. Make a commit and push it.
2. Open the commit on GitHub. You should see a green **Verified** badge.

If you see **Unverified**, check that the email in your commit (`git config user.email`) is a verified email on your GitHub account, and that you added the key as a **Signing Key**.

To sign only one commit (if you did not turn on `commit.gpgsign`), add `-S`:

```bash
git commit -S -m "feat: add login page"
```

## 3. Tidy your commits before review

### Why

While you work, you may make messy commits like "wip" or "fix typo". You can clean them up before you ask for review. A clean list of commits is easier to review and easier to undo later.

Only do this on your own branch, and before others build on it.

Before:

```text
8a1b2c3 fix typo
7d8e9f0 wip
6c5b4a3 more login stuff
5f4e3d2 feat: add login page
```

After:

```text
5f4e3d2 feat: add login page
```

### Squash or reword the last few commits

```bash
git rebase -i HEAD~3
```

An editor opens with one line per commit, oldest first:

```text
pick 6c5b4a3 more login stuff
pick 7d8e9f0 wip
pick 8a1b2c3 fix typo
```

Change `pick` to:

- `reword` (or `r`) to change the message,
- `squash` (or `s`) to join the commit into the one above it,
- `fixup` (or `f`) to join it and throw away its message.

For example:

```text
pick 6c5b4a3 more login stuff
fixup 7d8e9f0 wip
fixup 8a1b2c3 fix typo
```

Save and close the editor. Then push with `git push --force-with-lease`.

If something goes wrong in the middle, you can always stop and go back:

```bash
git rebase --abort
```

### Fix an older commit later

```bash
git commit --fixup <commit-sha>           # make a fix commit for that commit
git rebase -i --autosquash origin/main    # Git puts the fix in the right place
```

`--autosquash` moves each `fixup!` commit under the commit it fixes and marks it as `fixup` for you. You only need to save and close the editor.

If your team uses squash and merge, messy commits matter less, because the PR becomes one commit on `main`.

### Common mistakes

- **Rebasing a shared branch.** If someone else pushed to the branch, a rebase rewrites their commits too. Talk to them first, or use merge.
- **Using `git push --force` instead of `--force-with-lease`.** Plain `--force` can delete someone else's commits without warning.
- **Tidying after the review started.** Reviewers lose track of what changed. Once review starts, add new commits instead.

## 4. Stacked PRs

### What and why

Sometimes a big change is easier to review as a chain of small PRs, where each one builds on the one before. These are called stacked PRs.

For example, a login feature could be split into:

1. PR A: branch `feat/login-api` into `main`. The backend part.
2. PR B: branch `feat/login-page`, created from `feat/login-api`, with **base** set to `feat/login-api`. The page that uses the API.

Reviewers see only the new changes in each PR. You can keep working on PR B while PR A is in review.

### Create the stack

```bash
git switch main
git pull
git switch -c feat/login-api
# ... commit the API work ...
git push -u origin feat/login-api
gh pr create --base main --title "feat: add login API"

git switch -c feat/login-page              # start from feat/login-api
# ... commit the page work ...
git push -u origin feat/login-page
gh pr create --base feat/login-api --title "feat: add login page"
```

In PR B's description, say that it depends on PR A, for example "Depends on #11".

### When the first PR changes

If you add commits to PR A after review, bring them into PR B:

```bash
git switch feat/login-page
git merge feat/login-api      # or: git rebase feat/login-api
git push
```

### When the first PR is merged

When PR A is merged and its branch is deleted, GitHub changes the base of PR B to `main` by itself. If PR A was squash merged, rebase PR B so it does not show PR A's old commits again. This uses your local copy of `feat/login-api`, so do not delete it before this step:

```bash
git fetch origin
git rebase --onto origin/main feat/login-api feat/login-page
git push --force-with-lease
```

Read this command as: "take the commits that are on `feat/login-page` but not on `feat/login-api`, and replay them on top of `origin/main`."

Keep stacks short, two or three PRs. Long stacks are hard to keep up to date.

## 5. Merge queue

### What and why

In a busy repo, many PRs are ready at the same time. Each one passed its checks alone, but together they may break `main`. A merge queue fixes this: when you click **Merge when ready**, GitHub adds the PR to a queue, tests it together with the PRs ahead of it, and merges it only if the checks still pass.

If a PR fails in the queue, GitHub takes it out of the queue, and the PRs behind it keep going.

### Set it up

- Turn it on with the **Require merge queue** branch rule ([Guide 6](06-protecting-branches.md)).
- Your CI workflow must also run on the `merge_group` event:

```yaml
on:
  pull_request:
  merge_group:
```

If you forget `merge_group`, the checks never run inside the queue, and PRs wait in the queue and then fail.

Merge queues are available for repos owned by an organization: public repos on any plan, and private repos on GitHub Enterprise Cloud.

### Do you need it?

For a solo project or a small team, you usually do not. The **Require branches to be up to date before merging** rule is enough. A merge queue helps when many PRs are merged every day and people keep clicking **Update branch** again and again.

## Summary

| Topic | Do it when |
| --- | --- |
| `.gitignore` and secrets | Always, from the first commit. |
| Signed commits | When your team or repo requires it, or you want the Verified badge. |
| Tidy commits | Before you ask for review, on your own branch. |
| Stacked PRs | When one change is too big for one easy review. |
| Merge queue | When a busy team merges many PRs a day. |
