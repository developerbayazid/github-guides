# 15. Checklists

Checklists help you do the same good steps every time, even when you are busy. Each list below is a markdown task list. You can copy it into a PR description, an issue or your notes, and tick the boxes as you go.

On GitHub, a task list in a PR or issue shows real checkboxes that you can click.

## How to use these checklists

- **Copy only what you need.** A one-line typo fix does not need every step.
- **Tick a box only when it is really true.** A ticked box that is not true is worse than an empty one.
- **Add your team's own steps.** For example, "update the changelog" or "add a screenshot".
- **Put the most used list in your PR template** ([Guide 5](05-pr-templates.md)), so it appears in every PR by itself.

## Author checklist (every PR)

### Before you start

- [ ] `git switch main` and `git pull`, so you start from the newest code.
- [ ] `git switch -c <type>/<short-name>`, for example `feat/login-page`.
- [ ] The change is small enough for one PR. If not, split it.

### While you work

- [ ] Make small commits in Conventional Commits format, for example `feat: add login page` ([Guide 3](03-conventional-commits.md)).
- [ ] No passwords, keys or `.env` files in the commits ([Guide 18](18-more-topics.md)).
- [ ] Run the project and test the change yourself.
- [ ] Run the lint and tests on your computer, if the project has them.

### Open the PR

- [ ] `git push -u origin <branch>`.
- [ ] Open the PR into `main` with a Conventional Commits title.
- [ ] Fill in every template section honestly. Write "None" for a section that does not apply.
- [ ] Link the issue with `Closes #<number>`.
- [ ] Add screenshots for any change people can see.
- [ ] Read your own diff in **Files changed** once before you ask for review.

### Review

- [ ] Wait for the checks (build, tests, preview deploy) to pass.
- [ ] Ask for review: a teammate, an AI review app, or both.
- [ ] Read each comment and decide if it is right.
- [ ] Fix with new commits on the same branch and push.
- [ ] Reply to each comment, then resolve it.
- [ ] Update the branch if it is behind `main`, and fix any conflicts.
- [ ] Re-request review if the changes were big.
- [ ] Update the PR description and checkboxes so they match the final code.

### Merge and after

- [ ] Choose the merge option and write a clear commit title.
- [ ] Delete the branch on GitHub and locally, then `git pull` on `main`.
- [ ] Check that the deploy (if any) worked and the linked issue is closed ([Guide 12](12-after-the-merge.md)).

## Reviewer checklist

### Understand the change

- [ ] Read the title and description. Understand the goal.
- [ ] Check that the checks passed. If the build is red, ask the author to fix it first.
- [ ] Run it locally if needed: `gh pr checkout <number>`.

### Read the code

- [ ] Read every file in **Files changed** and tick **Viewed**.
- [ ] **It works:** it does what the description says.
- [ ] **It is correct:** no bugs, missing cases or wrong values.
- [ ] **It is safe:** no secrets in the code, user input is checked.
- [ ] **It is clear:** good names, small functions, no dead code.
- [ ] **It is tested:** tests, or clear manual testing steps.
- [ ] **Docs are updated** if the change affects how people use the project.

### Write the review

- [ ] Label your comments: `blocking:`, `suggestion:`, `question:`, `nit:`, `praise:` ([Guide 7](07-code-review-for-reviewers.md)).
- [ ] Use suggestion blocks for small fixes.
- [ ] Say what is good, not only what is wrong.
- [ ] Finish with **Comment**, **Approve** or **Request changes**.
- [ ] Review again when the author asks.

## Before-merge checklist

Use this right before you click the merge button.

- [ ] All required checks are green.
- [ ] The required approvals are there.
- [ ] All conversations are resolved, each with a reply.
- [ ] There are no conflicts, and the branch is up to date with `main`.
- [ ] The PR description and checkboxes match the final code.
- [ ] The merge method is right (for example **Squash and merge**).
- [ ] The commit title follows Conventional Commits, for example `feat: add login page (#12)`.

## Repo setup checklist (solo)

- [ ] Protect `main` with a ruleset: require a PR, 0 approvals, block force pushes, restrict deletions, empty bypass list ([Guide 6](06-protecting-branches.md)).
- [ ] Add `.github/pull_request_template.md` and merge it into `main`.
- [ ] Add a `.gitignore` before the first real commit.
- [ ] If you use an AI review app, install it on this repo only.
- [ ] Turn on **Automatically delete head branches**.

For a team, use the checklist at the end of [Guide 13](13-team-setup.md).

## Contributing to someone else's repo

Use this when you send a PR to a project where you do not have write access ([Guide 17](17-forks-and-open-source.md)).

- [ ] Read `README.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`.
- [ ] For a big change, open an issue first and ask if the maintainers want it.
- [ ] Fork the repo and add the `upstream` remote.
- [ ] Create a branch from the newest `upstream/main`. Do not work on your fork's `main`.
- [ ] Follow the project's style, commit format and test steps.
- [ ] Open the PR from your fork's branch to the original repo's `main`.
- [ ] Keep **Allow edits by maintainers** ticked.
- [ ] Answer review comments politely and quickly.

## A ready-to-paste PR checklist

You can paste this short version at the end of any PR description:

```markdown
## Checklist

- [ ] I tested the change locally
- [ ] Lint and tests pass
- [ ] I read my own diff
- [ ] No secrets or `.env` files in the commits
- [ ] Docs updated (or not needed)
- [ ] Linked issue: Closes #
```
