# 1. What a pull request is

A pull request (PR) is a request to merge the commits from one branch into another branch, usually `main`.

It is also a place to talk about the change. People and AI tools read the code, leave comments, and decide if it is ready.

The running example in these guides is a sample repo called `my-app` and its PR #12, "feat: add login page".

## The three parts of a PR

- **The branches:** the base branch, where the code goes (`main`), and the compare branch, which holds your work (`feat/login-page`).
- **The description:** what changed, why, and how you tested it.
- **The conversation:** comments, reviews, checks and the merge button.

## The tabs on a PR page

- **Conversation:** the description, comments, reviews and the merge box.
- **Commits:** every commit on the branch.
- **Checks:** the results of automatic checks, such as a build, tests or a preview deploy.
- **Files changed:** the diff. This is where reviewers leave comments on single lines.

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
