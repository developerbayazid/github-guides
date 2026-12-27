# 14. Common problems and fixes

Everyone hits these problems. Most of them have a simple fix once you know what the message means.

Use the table to find your problem fast. Then read its section below for the exact message you may see and the steps to fix it.

## Quick table

| Problem | Why it happens | Fix |
| --- | --- | --- |
| PR template does not show | It is not on the default branch yet. | Merge the template into `main` first ([Guide 5](05-pr-templates.md)). |
| Cannot approve my own PR | GitHub does not allow it. | Use 0 required approvals when you work alone ([Guide 6](06-protecting-branches.md)). |
| Push to `main` is rejected | Your branch rules are working. | Make a branch and a PR. |
| Merge button is grey | A rule is not met yet. | Read the merge box: it lists what is missing, such as a review or a check. |
| Status check is not in the ruleset list | The check has not run in the repo recently. | Open a PR so it runs once, then add it. |
| AI review did not start | The app did not start by itself, or the plan limit is used up. | Comment `@coderabbitai review`, and check your plan's limit. |
| Copilot review is missing | Your Copilot plan does not include code review. | Use another reviewer, or change the plan. |
| Comment marked Outdated | The code under it changed. | Check it, then reply and resolve. |
| Resolved but not replied | Others cannot see what you did. | Reply first, then resolve. |
| "This branch has conflicts" | The same lines changed in `main` and in your branch. | Update your branch and fix the conflict ([Guide 10](10-keeping-your-branch-up-to-date.md)). |
| Push rejected after a rebase | Rebase rewrote your branch history. | `git push --force-with-lease` on your own feature branch. |
| Push rejected because the branch is behind | Someone else pushed to the same branch. | `git pull`, fix any conflict, then push again. |
| "has no upstream branch" | The branch was never pushed before. | `git push -u origin <branch>`. |
| "Permission denied (publickey)" | Your SSH key is not set up for GitHub. | Add your SSH key to GitHub, or use HTTPS. |
| Committed to `main` by mistake | You forgot to create a branch first. | Move the commit to a new branch, then reset `main`. |
| PR points to the wrong base branch | The base was not `main` when you opened it. | Click **Edit** next to the PR title and change the base. |
| Merge title is not in Conventional Commits format | GitHub filled in its default title. | Edit the Commit message box before you confirm the merge ([Guide 11](11-merging.md)). |
| `git branch -d` says the branch is not merged | After a squash merge, the commits on `main` are new ones. | If the PR is merged, use `git branch -D`. |
| Opening a new PR for each fix | Not needed. | Push more commits to the same branch. |
| Committed a password or key | It is now in the history. | Change the password or key at once, then remove it from the code. Removing it from the code alone is not enough. |

## PR template does not show

**What you see:** you open a new PR, but the description box is empty. The headings from your template are missing.

**Why:** GitHub reads the template from the **default branch** (usually `main`). If the template is only on your feature branch, GitHub cannot see it yet.

**Fix:**

1. Put the template on its own branch, for example `chore/add-pr-template`.
2. Open a PR for it and merge it into `main`.
3. Open your other PRs after that. The template now appears.

Also check the file name and place: `.github/pull_request_template.md`. See [Guide 5](05-pr-templates.md).

## Cannot approve my own PR

**What you see:** on your own PR, the **Approve** option is missing or greyed out. You can only leave a comment.

**Why:** GitHub never lets the author approve their own PR. A review is meant to be a second pair of eyes.

**Fix:**

- If you work alone, set **Required approvals** to 0 in your ruleset. You still get the safety of PRs, without needing an approval.
- In a team, ask a teammate to review.

See [Guide 6](06-protecting-branches.md).

## Push to `main` is rejected

**What you see** (with a ruleset):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'github.com:your-username/my-app.git'
```

With a classic branch protection rule, the message starts with `GH006: Protected branch update failed for refs/heads/main.`

**Why:** this is good news. Your branch rules are working. They block direct pushes to `main`.

**Fix:** move your commit to a branch and open a PR. If the commit is already on your local `main`, see [Committed to `main` by mistake](#committed-to-main-by-mistake) below.

## Merge button is grey

**What you see:** the merge button is grey and you cannot click it. The merge box shows messages such as **Review required**, **Some checks were not successful**, or **Merging is blocked**.

**Why:** one of your branch rules is not met yet.

**Fix:** read the merge box from top to bottom. It lists each missing thing. Common ones:

| Message in the merge box | What to do |
| --- | --- |
| Review required | Ask a reviewer to approve. |
| Changes requested | Fix the comments, then ask the reviewer to look again. |
| Some checks were not successful | Click **Details** next to the red check and fix the error. |
| Some checks haven't completed yet | Wait for the checks to finish. |
| This branch has conflicts that must be resolved | Update your branch and fix the conflicts ([Guide 10](10-keeping-your-branch-up-to-date.md)). |
| This branch is out-of-date with the base branch | Click **Update branch**. |
| Unresolved conversations | Reply to the open review threads and resolve them. |

## Status check is not in the ruleset list

**What you see:** you want to add a required check (for example `build`) to your ruleset, but the name is not in the list.

**Why:** GitHub only lists checks that have run in the repo recently.

**Fix:**

1. Make sure your workflow file is on `main` (for example `.github/workflows/ci.yml`).
2. Open any PR so the check runs once.
3. Go back to the ruleset. The check name now appears. Add it.

The name you pick is the **job name** in the workflow, not the file name. See [Guide 13](13-team-setup.md).

## AI review did not start

**What you see:** you opened a PR, but the AI review app posted nothing.

**Why:** the app may be set to review only when asked, it may not be installed on this repo, or you may have used up the reviews in your plan for now.

**Fix:**

1. Check that the app is installed on this repo: **Settings > GitHub Apps** (or **Integrations**).
2. Ask for a review in a comment. For CodeRabbit:

```text
@coderabbitai review
```

3. If the app replies with a limit message, wait until your allowance resets. It is not a problem with your code.

See [Guide 8](08-ai-code-review.md).

## Copilot review is missing

**What you see:** you cannot add **Copilot** as a reviewer, or nothing happens when you do.

**Why:** Copilot code review only works if your Copilot plan includes it.

**Fix:** use a human reviewer or another AI review app, or check your Copilot plan in your GitHub settings.

## Comment marked Outdated

**What you see:** a review comment is folded and has an **Outdated** label.

**Why:** you pushed a commit that changed the lines the comment was on. **Outdated does not mean resolved.** It only means the code under the comment changed.

**Fix:**

1. Click the comment to open it.
2. Check that your new code really answers it.
3. Reply with what you did, then click **Resolve conversation**.

## Resolved but not replied

**What you see:** all threads are resolved, but a reviewer asks "What did you change?"

**Why:** resolving only folds the thread. Nobody can see what you did unless you write it.

**Fix:** reply first, then resolve. A short reply is enough:

```text
Fixed in 3c4d5e6. The form now shows "Wrong password" when the password is wrong.
```

## "This branch has conflicts"

**What you see on GitHub:** `This branch has conflicts that must be resolved`.

**What you see in the terminal** when you merge `main` into your branch:

```text
Auto-merging app/login/page.tsx
CONFLICT (content): Merge conflict in app/login/page.tsx
Automatic merge failed; fix conflicts and then commit the result.
```

**Why:** the same lines changed on `main` and on your branch. Git cannot choose for you.

**Fix:**

```bash
git switch main
git pull
git switch feat/login-page
git merge main            # Git stops and shows the conflicts
# open each file, choose the right lines, delete the <<<<<<< ======= >>>>>>> markers
git add app/login/page.tsx
git commit                # finish the merge
git push
```

See [Guide 10](10-keeping-your-branch-up-to-date.md) for a full example.

## Push rejected after a rebase

**What you see:**

```text
 ! [rejected]        feat/login-page -> feat/login-page (non-fast-forward)
error: failed to push some refs to 'github.com:your-username/my-app.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart.
```

**Why:** a rebase rewrites your commits, so your local branch and the GitHub branch no longer match.

**Fix:** if this is your own feature branch and you just rebased, push with:

```bash
git push --force-with-lease
```

`--force-with-lease` refuses to push if someone else pushed to the branch since your last fetch. If it refuses with `(stale info)`, run `git fetch`, look at the new commits, and decide what to keep before you try again.

Never force push to `main`.

## Push rejected because the branch is behind

**What you see:** the same `non-fast-forward` message as above, but you did **not** rebase.

**Why:** someone else (or you, from another computer, or a reviewer who used **Commit suggestion**) pushed a commit to the same branch.

**Fix:** get their commits first, then push:

```bash
git pull               # bring in the new commits
# fix any conflicts
git push
```

Do not use force push here. It would delete their commits.

## "has no upstream branch"

**What you see:**

```text
fatal: The current branch feat/login-page has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feat/login-page
```

**Why:** this is the first push of the branch. Git does not know where to send it yet.

**Fix:**

```bash
git push -u origin feat/login-page
```

`-u` is the short form of `--set-upstream`. After this, plain `git push` works.

## "Permission denied (publickey)"

**What you see:**

```text
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

**Why:** you are using an SSH address, but GitHub does not know your SSH key.

**Fix:**

1. Check whether you have a key: `ls ~/.ssh/id_ed25519.pub`.
2. If not, create one: `ssh-keygen -t ed25519 -C "you@example.com"`.
3. Copy the public key (`cat ~/.ssh/id_ed25519.pub`) and add it on GitHub in **Settings > SSH and GPG keys > New SSH key**.
4. Test it: `ssh -T git@github.com`. You should see a greeting with your username.

The same message can also appear if you have no access to the repo, or if the repo name is wrong. Check the address with `git remote -v`.

## Committed to `main` by mistake

**What you see:** you made commits, then noticed you are on `main`, not on a branch. If your branch rules work, the push to `main` is rejected.

**Fix:** move the commits to a new branch, then put `main` back the way it is on GitHub.

```bash
git switch -c feat/login-page     # new branch that keeps your commits
git switch main
git reset --hard origin/main      # put local main back to match GitHub
git switch feat/login-page
git push -u origin feat/login-page
```

Be careful: `git reset --hard` deletes uncommitted changes on `main`. Commit or stash them first. Your committed work is safe on the new branch.

## PR points to the wrong base branch

**What you see:** the PR shows many commits that are not yours, or it targets `develop` instead of `main`.

**Fix:**

1. Click **Edit** next to the PR title.
2. Change the **base** branch to the right one.
3. Check the **Files changed** tab again.

With the GitHub CLI:

```bash
gh pr edit 12 --base main
```

## Merge title is not in Conventional Commits format

**What you see:** after a merge, `main` has a commit like `Merge pull request #12 from your-username/feat/login-page` or a squash title you did not want.

**Fix:** you cannot change it safely after the merge, because `main` is protected. Next time, edit the **Commit message** box before you click **Confirm merge**. For squash merges, you can also set the default to the PR title in **Settings > General > Pull Requests**. See [Guide 11](11-merging.md).

## `git branch -d` says the branch is not merged

**What you see:**

```text
error: the branch 'feat/login-page' is not fully merged.
hint: If you are sure you want to delete it, run 'git branch -D feat/login-page'.
```

**Why:** after a squash merge, the commit on `main` is a new commit. Git does not see your branch commits on `main`.

**Fix:** check on GitHub that PR #12 says **Merged**. Then:

```bash
git branch -D feat/login-page
```

See [Guide 12](12-after-the-merge.md).

## Opening a new PR for each fix

**What you see:** you get review comments, fix them, and open PR #13, PR #14 and so on.

**Why:** many beginners think a PR is fixed once it is opened.

**Fix:** keep one PR. Push new commits to the same branch. The PR updates by itself, and the review history stays in one place. See [Guide 9](09-handling-review-feedback.md).

## Committed a password or key

**What you see** (if GitHub push protection is on):

```text
remote: error: GH009: Secrets detected! This push failed.
```

If push protection is off, the push may succeed, and the secret is now on GitHub.

**Why:** a file with a secret, like `.env`, was committed.

**Fix:**

1. **Change the password or key at once** (make a new one and turn off the old one). Treat the old one as stolen.
2. Remove the secret from the code and add the file to `.gitignore`.
3. If the commit was not pushed yet, undo it: `git reset --soft HEAD~1`, fix the files, then commit again.
4. If it was pushed, removing it in a new commit is not enough, because it stays in the history. See [Guide 18](18-more-topics.md) for how to remove it from the history.

## Still stuck?

- Read the whole error message. The last lines often include a `hint:` with the exact command to run.
- Run `git status`. It tells you which branch you are on and what Git expects next.
- Search the exact error text. Most Git errors have a clear, well-known fix.
