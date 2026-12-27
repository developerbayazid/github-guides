# 12. After the merge

Your PR is merged. The code is on `main`. But the job is not finished yet. A few small steps keep your repo clean and help you catch problems early.

This guide covers:

- Deleting the branch, on GitHub and on your computer
- Updating your local `main`
- Checking that the change really works
- Tagging a release (optional)
- Undoing a merged PR if something goes wrong

## Why clean up?

Old branches pile up fast. After a few months you may have 50 branches, and nobody knows which ones are still needed. Deleting a branch after its PR is merged keeps the list short and clear.

Deleting a merged branch is safe. The commits are already on `main`, and the PR page keeps the full history of the discussion. If you ever need the branch again, the merged PR page has a **Restore branch** button.

## 1. Delete the branch on GitHub

On the merged PR page, click **Delete branch**.

To make GitHub do this every time, turn on **Settings > General > Automatically delete head branches**. After that, GitHub deletes the branch as soon as the PR is merged.

You can also merge and delete in one command with the GitHub CLI:

```bash
gh pr merge 12 --squash --delete-branch
```

This deletes the branch on GitHub and on your computer, and moves you back to `main`.

## 2. Clean up on your computer

Your local copy still has the old branch, and your `main` does not have the merged code yet. Run these commands:

```bash
git switch main                  # go back to main
git pull                         # get the merged code
git branch -d feat/login-page    # delete the local branch
git fetch --prune                # forget branches that were deleted on GitHub
```

Sample output:

```text
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

$ git pull
Updating a1b2c3d..e4f5a6b
Fast-forward
 app/login/page.tsx | 42 ++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 42 insertions(+)

$ git branch -d feat/login-page
Deleted branch feat/login-page (was 3c4d5e6).

$ git fetch --prune
From github.com:your-username/my-app
 - [deleted]         (none)     -> origin/feat/login-page
```

The `Your branch is up to date` line only means "up to date with what Git knew at the last fetch". That is why you still need `git pull`.

### When `git branch -d` refuses

`git branch -d` only deletes a branch that is merged. After a **squash merge**, Git may say the branch is not merged:

```text
$ git branch -d feat/login-page
error: the branch 'feat/login-page' is not fully merged.
hint: If you are sure you want to delete it, run 'git branch -D feat/login-page'.
```

This happens because squash merge makes a brand new commit on `main`. Git compares commits, not content, so it does not see that your work is already there.

If you are sure the PR is merged, use the capital `-D` to delete it anyway:

```bash
git branch -D feat/login-page
```

Only use `-D` when you are sure. It deletes the branch even if it has work that is not on `main`.

### Clean up many old branches at once

List local branches that are already merged into `main`:

```bash
git branch --merged main
```

Sample output:

```text
  feat/login-page
  fix/wrong-password-error
* main
```

Delete them one by one with `git branch -d`. Do not delete `main` itself.

## 3. Check the result

A green merge does not always mean everything works. Check these things:

- **The commit is on `main`:** open the repo on GitHub, click **Commits**, and look for `feat: add login page (#12)`.
- **The deploy worked:** if the project deploys from `main`, open the deploy logs or the live site. Try the login page yourself.
- **The checks on `main` passed:** look for a green check mark next to the newest commit on `main`. Other PRs merged at the same time can break things even when each PR was fine alone.
- **The issue is closed:** if the PR description said `Closes #8`, open issue #8 and check that it is closed and linked to the PR.

From the terminal:

```bash
git log --oneline -3     # see the newest commits on main
gh run list --limit 3    # see the newest GitHub Actions runs
gh issue view 7          # check the linked issue
```

Sample output of `git log`:

```text
e4f5a6b (HEAD -> main, origin/main) feat: add login page (#12)
a1b2c3d fix: correct footer links (#11)
9f8e7d6 docs: add setup steps to README (#10)
```

## 4. Tag a release (optional)

Some projects mark important versions with a **tag**, for example `v1.2.0`. A tag is a name that points to one commit. It does not change the code.

```bash
git switch main
git pull
git tag -a v1.2.0 -m "Add login page"   # create an annotated tag
git push origin v1.2.0                  # send the tag to GitHub
```

To turn the tag into a GitHub release with notes made from the merged PRs:

```bash
gh release create v1.2.0 --generate-notes
```

Many projects use version numbers like `MAJOR.MINOR.PATCH`:

- **MAJOR** goes up for a breaking change.
- **MINOR** goes up for a new feature, like the login page.
- **PATCH** goes up for a bug fix.

If your project does not ship versions, you can skip this step.

## 5. Undo a merged PR

Sometimes a merged PR breaks something. Do not try to remove the commit from `main` by rewriting history. Other people may already have pulled it, and your branch rules should block force pushes anyway ([Guide 6](06-protecting-branches.md)).

Instead, **revert** it. A revert is a new commit that does the exact opposite of the old one. The history stays honest: everyone can see what was added and what was undone.

### Revert on GitHub (easiest)

1. Open the merged PR (#12).
2. Click **Revert** near the bottom of the page.
3. GitHub creates a new branch and a new PR that undoes the change.
4. Review and merge that PR like any other.

### Revert from the terminal

```bash
git switch main
git pull
git switch -c revert/login-page
git log --oneline -5             # find the commit you want to undo
git revert <commit-sha>          # creates a new commit that undoes the old one
git push -u origin revert/login-page
```

Then open a PR for `revert/login-page`.

Sample output:

```text
$ git revert e4f5a6b
[revert/login-page 7b8c9d0] Revert "feat: add login page (#12)"
 1 file changed, 42 deletions(-)
 delete mode 100644 app/login/page.tsx
```

Git opens your editor so you can change the message. The default message is fine. You can also add a line that says why, for example `The login page breaks on mobile.`

If the commit you are undoing is a merge commit, add `-m 1`:

```bash
git revert -m 1 <commit-sha>
```

The `-m 1` tells Git to keep the `main` side and undo the branch side.

### Bring the change back later

When the problem is fixed, you can bring the feature back. The simplest way is to revert the revert:

```bash
git revert 7b8c9d0     # the sha of the revert commit
```

Then add your fix in a new commit on the same branch, and open a PR as usual.

## Good and bad habits

| Good | Bad |
| --- | --- |
| Delete the branch right after the merge. | Keep dozens of old branches "just in case". |
| Run `git pull` on `main` before you start the next branch. | Start a new branch from an old `main`, and get conflicts later. |
| Undo a bad PR with a revert PR. | Force push to `main` to remove a commit. |
| Check the live site after a deploy. | Trust the green merge and walk away. |

## Common mistakes

- **Starting the next task on the old branch.** After the merge, switch to `main` and pull first. Then make a new branch.
- **Forgetting `git pull` on `main`.** Your next branch will start from old code.
- **Using `git branch -D` too fast.** Check that the PR is merged before you force delete.
- **Reverting the wrong commit.** Run `git log --oneline` and read the messages carefully before you revert.

## Quick checklist

- [ ] Branch deleted on GitHub
- [ ] `git switch main` and `git pull`
- [ ] Local branch deleted, `git fetch --prune` done
- [ ] Commit is on `main`, checks on `main` are green
- [ ] Deploy checked (if the project deploys from `main`)
- [ ] Linked issue is closed
- [ ] Release tagged (only if your project uses releases)
