# Pull requests and code review guide

This is the one-page version of the guides in this repo. It explains pull requests (PRs) and code review in simple steps. The running example is a sample repo called `my-app` and its PR #12, "feat: add login page". For more detail on each part, see the numbered guides listed in the [README](README.md).

## 1. What a pull request is

A pull request is a request to merge the commits from one branch into another branch, usually `main`.

It is also a place to talk about the change. People (and AI tools) read the code, leave comments, and decide if it is ready.

A PR has three parts:

- **The branches:** the base branch (where the code goes, `main`) and the compare branch (your work, `feat/login-page`).
- **The description:** what changed, why, and how you tested it.
- **The conversation:** comments, reviews, checks and the merge button.

## 2. The PR lifecycle

Every PR goes through the same steps.

1. **Branch:** create a branch from an up-to-date `main`.
2. **Commit:** make small commits with clear messages.
3. **Push:** push the branch to GitHub.
4. **Open:** open a PR from your branch into `main` and fill in the template.
5. **Checks:** automatic checks run (build, tests, preview deploy).
6. **Review:** humans or AI read the code and leave comments.
7. **Fix:** push new commits to the same branch. The PR updates by itself.
8. **Resolve:** reply to each comment and mark it resolved.
9. **Merge:** merge into `main` when the rules are met.
10. **Clean up:** delete the branch and update your local `main`.

Every PR, small or big, goes through these ten steps.

## 3. Branches and naming

Never work directly on `main`. Make one branch per change.

A good branch name has a type and a short description:

```text
feat/login-page               # new feature
fix/wrong-password-error       # bug fix
docs/update-readme             # documentation only
chore/add-pr-template          # setup or tooling work
```

Commands:

```bash
git switch main
git pull                                # get the latest main first
git switch -c feat/login-page   # create and move to the new branch
# ... edit files ...
git push -u origin feat/login-page   # first push of the branch
```

## 4. Conventional Commits

Conventional Commits is a simple format for commit messages:

```text
<type>: <short description in lowercase, no full stop>
```

Common types:

| Type | Use it for |
| --- | --- |
| `feat` | a new feature |
| `fix` | a bug fix |
| `docs` | documentation only |
| `style` | formatting, no logic change |
| `refactor` | code change that is not a fix or a feature |
| `test` | adding or fixing tests |
| `chore` | setup, tools, config |

Example commits on PR #12:

```text
feat: add login page
fix: show an error for a wrong password
```

Tips:

- Write in the imperative mood: "add", not "added" or "adds".
- Keep the first line under about 72 characters.
- Put longer details in the body, after an empty line.

## 5. PR templates

A PR template fills the description box with headings every time someone opens a PR. Put it at `.github/pull_request_template.md`. A simple template has Summary of changes, Reason for the changes, Testing or verification, and a Review checklist.

**Why it had to be on `main` first:** GitHub reads the template from the default branch. If the template exists only on your feature branch, GitHub does not see it when you open the PR. So add the template in its own PR and merge it into `main` first. Open your other PRs after that.

Tips for filling it in:

- Tick a checkbox only when it is really true.
- Update the description when the PR changes. For example, tick "AI review feedback addressed" after you fix and resolve the AI comments, before you merge.

## 6. Branch protection and rulesets

A ruleset is a list of rules GitHub enforces on a branch. A simple "Protect Main" ruleset for a solo repo does this:

| Rule | What it means |
| --- | --- |
| Require a pull request | Nobody can push straight to `main`. All changes go through a PR. |
| Required approvals: 0 | A PR is needed, but no approval is needed to merge. |
| Block force pushes | Nobody can rewrite the history of `main`. |
| Restrict deletions | Nobody can delete `main`. |
| Empty bypass list | Even the owner must follow the rules. |

**Why 0 approvals:** GitHub does not let the author approve their own PR. If you work alone and require 1 approval, you can never merge. In a team, 1 or 2 approvals is normal.

Other useful rules for later:

- **Require status checks to pass:** the build must be green before merging.
- **Require conversation resolution:** every review thread must be resolved before merging.

## 7. Code review

### Human review

A reviewer can leave three kinds of review:

- **Comment:** general feedback, no decision.
- **Approve:** the change is good to merge.
- **Request changes:** the change must be fixed first. This blocks the merge if your rules need approval.

Comments can be on the whole PR or on a single line in "Files changed".

### AI review

AI tools read the diff and post comments like a human reviewer.

**CodeRabbit** is a GitHub App that reviews pull requests. Install it only on the repos that need it: give an app access to the fewest repos it needs.

- Depending on its settings, it reviews new PRs by itself. You can also start a review by commenting `@coderabbitai review`.
- It posts a summary, inline comments marked by importance (for example "Minor"), and sometimes a "Prompt to fix" for AI coding tools.
- Free plans and trials have limits. A message like "Review limit reached" means you used your review allowance for now and must wait. It is not a problem with your code.

**GitHub Copilot review** works only if your Copilot plan includes code review. Without it, the option to ask Copilot as a reviewer does not appear or does not work.

### OAuth app authorization vs installing a GitHub App

These two screens look similar but do different things:

- **Authorizing (OAuth):** you let the tool know who you are and act as you. This is like "Sign in with GitHub" on the tool's website.
- **Installing a GitHub App:** you give the app access to chosen repositories. It then works as its own bot account, for example `coderabbitai[bot]`.

Many AI review apps ask for both: authorization, so you can log in to their dashboard, and installation, so their bot can read and comment on your repo.

## 8. Handling review comments

### Read

Open each comment and decide: is it right, partly right, or wrong? AI reviewers can be wrong. You are still the owner of the code.

### Fix with new commits

Fix the problem on the same branch and push. Do not open a new PR.

```bash
git add app/login/page.tsx
git commit -m "fix: show an error for a wrong password"
git push
```

The PR updates by itself, and the new commit appears in the timeline.

### Reply vs resolve

- **Reply:** you answer the reviewer. Say what you did: "Fixed in the latest commit" or "Kept as is, because ...". It helps people who read the PR later.
- **Resolve:** you mark the thread as done. GitHub folds it. Resolve only after the problem is really handled.

Good habit: reply first, then resolve.

### Outdated comments

When you push a commit that changes the lines a comment was on, GitHub marks that comment "Outdated" and folds it. It does not mean the comment was resolved or wrong. It only means the code under it has changed. Open it and check that your fix really answers it.

### Re-request a review

After fixing, ask for another look:

- For a person: click the circular arrows icon next to their name under "Reviewers".
- For CodeRabbit: comment `@coderabbitai review` again. (Watch your free-plan limit.)

## 9. Merging

### The three merge options

| Option | What happens on `main` | Good for |
| --- | --- | --- |
| Create a merge commit | All your branch commits stay, plus one extra merge commit. | Keeping full history of each commit. |
| Squash and merge | All your commits become one single commit. | Clean history: one PR, one commit. |
| Rebase and merge | Your commits are copied on top of `main` one by one, with no merge commit. | Clean history when every commit is already neat. |

The repo owner chooses which options are allowed in Settings > General > Pull Requests.

For small PRs, squash and merge is a good default. `main` then gets one clean commit like `feat: add login page (#12)`.

### The commit message fields

When you click merge, GitHub shows two boxes:

- **Commit message:** the first line (the title) of the commit on `main`.
- **Extended description:** the body of the commit, under the title.

For a merge commit, GitHub fills in `Merge pull request #12 from your-username/feat/login-page` as the title by default. That is fine, but if you want `main` to follow Conventional Commits, put the Conventional Commits line in the title and the merge line in the description:

```text
Commit message:        feat: add login page
Extended description:  Merge pull request #12 from your-username/feat/login-page
```

### After the merge

```bash
# on GitHub: click "Delete branch"
git switch main
git pull                                   # get the merged code
git branch -d feat/login-page   # delete the local branch
```

## 10. Common gotchas

- **Template not showing:** it is not on the default branch yet. Merge it to `main` first.
- **Cannot approve my own PR:** GitHub does not allow it. Use 0 required approvals when you work alone.
- **Push to `main` rejected:** your ruleset is working. Make a branch and a PR.
- **AI review did not start:** comment `@coderabbitai review`, and check your plan's review limit.
- **Copilot review missing:** your Copilot plan does not include code review.
- **Comment marked Outdated:** the code under it changed. Check it, then reply and resolve.
- **Resolved but not replied:** others cannot see what you did. Reply first, then resolve.
- **Merge title is not Conventional:** edit the Commit message box before you confirm the merge.
- **New PR for each fix:** not needed. Push more commits to the same branch.

## 11. Reusable checklist

Use this every time you make a PR.

1. `git switch main` and `git pull`.
2. `git switch -c <type>/<short-name>`.
3. Make small commits in Conventional Commits format.
4. `git push -u origin <branch>`.
5. Open the PR into `main` and fill in every template section honestly.
6. Wait for checks (build, tests, preview deploy) to pass.
7. Ask for review: a teammate, or `@coderabbitai review`.
8. Read each comment and decide if it is right.
9. Fix with new commits on the same branch and push.
10. Reply to each comment, then resolve it.
11. Re-request review if the changes were big.
12. Update the PR description and checkboxes.
13. Choose the merge option and write a clear commit title.
14. Delete the branch on GitHub and locally, then `git pull` on `main`.
