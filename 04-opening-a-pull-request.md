# 4. Opening a pull request

## Before you open it

- Pull the latest `main` and make sure your branch is based on it ([Guide 10](10-keeping-your-branch-up-to-date.md)).
- Run the project and check that your change works.
- Read your own diff once. You will often find a small mistake before anyone else does.

## Open it on GitHub

1. Push your branch: `git push -u origin feat/login-page`.
2. On the repo page, click **Compare & pull request**. Or go to **Pull requests** and click **New pull request**.
3. Check the two branches: **base** is `main`, **compare** is your branch.
4. Write the title and fill in the description ([Guide 5](05-pr-templates.md) has the template).
5. Choose **Create pull request**, or **Create draft pull request** if it is not ready yet.

## Open it from the terminal

With the GitHub CLI (`gh`):

```bash
gh pr create --base main --title "feat: add login page" --body "..."
gh pr create --fill        # use your commit messages for the title and description
gh pr create --draft       # open it as a draft
gh pr view --web           # open the PR in the browser
```

## A good title

Use the Conventional Commits format here too, because the title often becomes the commit on `main` when you squash and merge ([Guide 11](11-merging.md)):

```text
feat: add login page
```

## A good description

Answer four questions:

- **What** changed?
- **Why** was it needed?
- **How** did you test it?
- **What** should the reviewer look at most carefully?

Add screenshots for any change people can see on the page.

## Link an issue

If the PR fixes an issue, write a keyword and the issue number in the description:

```text
Closes #12
```

When the PR is merged into the default branch, GitHub closes issue #12 by itself. These keywords work: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`.

## Draft pull requests

A draft PR says "I am still working on this". It cannot be merged, and code owners are not asked to review it yet. When it is ready, click **Ready for review**.

On a free personal account, draft PRs work in public repos. For private repos you need GitHub Pro or a paid team plan.

## Reviewers, assignees and labels

These are in the right-hand side of the PR page:

- **Reviewers:** people you ask to review.
- **Assignees:** the people responsible for the PR, usually you.
- **Labels:** tags such as `bug` or `documentation`, to sort PRs.

## Keep PRs small

A small PR gets a faster and better review. If a PR changes more than a few hundred lines, think about splitting it into smaller PRs.
