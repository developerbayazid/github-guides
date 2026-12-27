# 1. What a pull request is

A pull request (PR) is a request to merge the commits from one branch into another branch, usually `main`.

It is also a place to talk about the change. People and AI tools read the code, leave comments, and decide if it is ready.

The running example in these guides is a sample repo called `my-app` and its PR #12, "feat: add login page".

## Why pull requests exist

You could push your code straight to `main`. Many people do this on small personal projects. But it has problems:

- Nobody checks the code before it reaches `main`.
- A mistake on `main` can break the live site or the work of other people.
- There is no record of why a change was made.

A pull request fixes this. Your work waits on its own branch until it is checked. Then it joins `main` in one clear step.

| Without pull requests | With pull requests |
| --- | --- |
| Code goes straight to `main`. | Code waits on a branch until it is ready. |
| Nobody reads it first. | People or AI review it first. |
| Automatic checks run after the code is on `main`, if at all. | Checks run before the code reaches `main`. |
| The reason for a change is lost. | The description and comments explain the change forever. |

## Is "pull request" the same as "merge request"?

Yes. GitHub calls it a pull request. GitLab calls the same idea a merge request (MR). The name "pull request" comes from the idea that you ask the project to "pull" your changes into its branch.

## The three parts of a PR

- **The branches:** the base branch, where the code goes (`main`), and the compare branch, which holds your work (`feat/login-page`).
- **The description:** what changed, why, and how you tested it.
- **The conversation:** comments, reviews, checks and the merge button.

You can read the direction of a PR like an arrow:

```text
main  <--  feat/login-page
base       compare
(target)   (your work)
```

## The tabs on a PR page

- **Conversation:** the description, comments, reviews and the merge box.
- **Commits:** every commit on the branch.
- **Checks:** the results of automatic checks, such as a build, tests or a preview deploy.
- **Files changed:** the diff. This is where reviewers leave comments on single lines.

The top of the page also shows the PR number (for example `#12`), the title, and a status badge:

| Badge | Meaning |
| --- | --- |
| **Open** | The PR is waiting for review or for a merge. |
| **Draft** | The author is still working on it. It cannot be merged yet. |
| **Merged** | The changes are now in the base branch. |
| **Closed** | The PR was closed without merging. It can be reopened. |

## A pull request is linked to a branch, not to a commit

This is the most important idea for beginners. The PR follows the branch. When you push a new commit to `feat/login-page`, the PR shows it at once. You do not need to open a new PR for each fix.

```bash
git switch feat/login-page
# ... fix something ...
git commit -am "fix: show an error for a wrong password"
git push
```

After the push, the new commit appears on the PR page, and the checks run again.

## The PR lifecycle

Every PR goes through the same steps. The next guides explain each one.

1. **Branch:** create a branch from an up-to-date `main`. ([Guide 2](02-branches-and-naming.md))
2. **Commit:** make small commits with clear messages. ([Guide 3](03-conventional-commits.md))
3. **Push and open:** push the branch and open a PR. ([Guide 4](04-opening-a-pull-request.md))
4. **Template:** fill in the PR template. ([Guide 5](05-pr-templates.md))
5. **Rules:** the branch rules decide what is needed to merge. ([Guide 6](06-protecting-branches.md))
6. **Review:** people or AI read the code and leave comments. ([Guides 7](07-code-review-for-reviewers.md) and [8](08-ai-code-review.md))
7. **Fix:** push new commits to the same branch. The PR updates by itself. ([Guide 9](09-handling-review-feedback.md))
8. **Stay up to date:** fix conflicts if `main` has moved on. ([Guide 10](10-keeping-your-branch-up-to-date.md))
9. **Merge:** merge into `main` when the rules are met. ([Guide 11](11-merging.md))
10. **Clean up:** delete the branch and update your local `main`. ([Guide 12](12-after-the-merge.md))

Every PR, small or big, goes through these steps.

## The whole flow in one example

Here is PR #12 from start to end, in short. Each step has its own guide with more detail.

```bash
# 1. Start from the latest main
git switch main
git pull

# 2. Make a branch
git switch -c feat/login-page

# 3. Work and commit
git add app/login/page.tsx
git commit -m "feat: add login page"

# 4. Push and open the PR
git push -u origin feat/login-page
gh pr create --base main --title "feat: add login page" --body "Adds a login page with email and password."

# 5. A reviewer leaves comments. You fix them on the same branch.
git commit -am "fix: show an error for a wrong password"
git push

# 6. Merge when the rules are met, then clean up
gh pr merge 12 --squash --delete-branch
git switch main
git pull
```

## Common mistakes

- **Working on `main`.** Always make a branch first. If you already made commits on `main` by mistake, see [Guide 2](02-branches-and-naming.md).
- **Opening a new PR for every fix.** Push more commits to the same branch instead.
- **Choosing the wrong base branch.** Check that the base is `main` (or the branch your team uses) before you create the PR.
- **A PR that does many things.** One PR should do one thing. Big mixed PRs are hard to review.

## Tips

- Think of a PR as a short story: the title is the headline, the description explains why, and the commits show how.
- Open the PR early as a draft if you want feedback before you finish ([Guide 4](04-opening-a-pull-request.md)).
- Even if you work alone, use PRs. They give you a history of your changes, a place for automatic checks, and a habit you will need in a team.
