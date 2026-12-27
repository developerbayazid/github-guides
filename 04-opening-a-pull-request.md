# 4. Opening a pull request

This guide shows how to open PR #12, "feat: add login page", from the branch `feat/login-page` into `main`.

## Before you open it

- Pull the latest `main` and make sure your branch is based on it ([Guide 10](10-keeping-your-branch-up-to-date.md)).
- Run the project and check that your change works.
- Run the tests and the linter, if the project has them.
- Read your own diff once. You will often find a small mistake before anyone else does.

### Self-review: read your own diff first

Before you ask anyone else to review, review it yourself:

```bash
git fetch origin
git diff origin/main...HEAD --stat     # which files changed, and how much
git diff origin/main...HEAD            # every changed line
```

Sample output of the first command:

```text
 app/login/page.tsx          | 64 ++++++++++++++++++++++++++++++++++
 components/LoginForm.tsx    | 48 ++++++++++++++++++++++++++
 components/Navbar.tsx       |  3 +-
 3 files changed, 114 insertions(+), 1 deletion(-)
```

Look for:

- `console.log` lines, commented-out code and "TODO" notes you forgot.
- Files that should not be there, such as `.env`, build output or editor settings.
- Changes that do not belong to this PR. Move them to another branch.

## Open it on GitHub

1. Push your branch: `git push -u origin feat/login-page`.
2. On the repo page, click **Compare & pull request**. Or go to **Pull requests** and click **New pull request**.
3. Check the two branches: **base** is `main`, **compare** is your branch.
4. Write the title and fill in the description ([Guide 5](05-pr-templates.md) has the template).
5. Choose **Create pull request**, or **Create draft pull request** if it is not ready yet.

The **Compare & pull request** button appears on the repo page for a short time after you push a branch. If you do not see it, use **Pull requests > New pull request** and pick the branches yourself.

When you push a new branch, Git also prints a link you can open:

```text
remote: Create a pull request for 'feat/login-page' on GitHub by visiting:
remote:      https://github.com/your-username/my-app/pull/new/feat/login-page
```

## Open it from the terminal

With the GitHub CLI (`gh`):

```bash
gh pr create --base main --title "feat: add login page" --body "..."
gh pr create --fill        # use your commit messages for the title and description
gh pr create --draft       # open it as a draft
gh pr view --web           # open the PR in the browser
```

More useful options:

```bash
gh pr create --base main --title "feat: add login page" --body-file pr-body.md
gh pr create --reviewer teammate-username --assignee @me --label feature
gh pr create --web         # fill in the form in the browser instead
```

`gh pr create` with no options asks you questions one by one. Sample session:

```text
$ gh pr create
? Where should we push the 'feat/login-page' branch? your-username/my-app

Creating pull request for feat/login-page into main in your-username/my-app

? Title feat: add login page
? Body <Received>
? What's next? Submit
https://github.com/your-username/my-app/pull/12
```

The last line is the link to your new PR.

## A good title

Use the Conventional Commits format here too, because the title often becomes the commit on `main` when you squash and merge ([Guide 11](11-merging.md)):

```text
feat: add login page
```

| Bad title | Why | Good title |
| --- | --- | --- |
| `Update` | Says nothing. | `feat: add login page` |
| `feat/login-page` | That is the branch name, not a title. | `feat: add login page` |
| `Fixed the bug from yesterday` | Nobody knows which bug. | `fix: show an error for a wrong password` |
| `WIP login` | Use a draft PR for work in progress. | `feat: add login page` (as a draft) |

## A good description

Answer four questions:

- **What** changed?
- **Why** was it needed?
- **How** did you test it?
- **What** should the reviewer look at most carefully?

Add screenshots for any change people can see on the page.

### A full example description for PR #12

```markdown
## Summary of changes

- Adds a login page at `/login` with email and password fields.
- Adds a `LoginForm` component with simple form checks.
- Adds a "Log in" link to the navbar.

## Reason for the changes

Users had no way to log in. This is the first step for user accounts.

Closes #8

## Testing or verification

- Ran the app locally with `npm run dev` and logged in with a test user.
- Tried a wrong password: the form shows "Wrong email or password".
- Tried an empty form: the button stays disabled.
- `npm test` passes.

## Notes for the reviewer

Please check the form checks in `components/LoginForm.tsx`.
I was not sure if we should allow login with a username too.

## Screenshots

| Before | After |
| --- | --- |
| (no login page) | ![login page](link-to-screenshot) |
```

### A weak description

```markdown
login page
```

The reviewer has to guess what it does, why, and whether you tested it. That makes the review slow.

### Add screenshots and videos

You can paste an image straight into the description box, or drag a file into it. GitHub uploads it and adds a link for you. Short screen recordings also work for things that move, such as a menu that opens.

## Link an issue

If the PR fixes an issue, write a keyword and the issue number in the description:

```text
Closes #8
```

When the PR is merged into the default branch, GitHub closes issue #8 by itself. These keywords work: `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`.

To close more than one issue, write the keyword for each one:

```text
Closes #8, closes #9
```

If you only want to mention an issue without closing it, write the number with no keyword, for example "Related to #8".

## Draft pull requests

A draft PR says "I am still working on this". It cannot be merged, and code owners are not asked to review it yet. When it is ready, click **Ready for review**.

On a free personal account, draft PRs work in public repos. For private repos you need GitHub Pro or a paid team plan.

Use a draft when:

- You want early feedback on the direction before you finish.
- You want the automatic checks to run while you keep working.
- You want others to see what you are working on.

From the terminal:

```bash
gh pr create --draft
gh pr ready 12             # mark PR #12 as ready for review
```

## Reviewers, assignees and labels

These are in the right-hand side of the PR page:

- **Reviewers:** people you ask to review.
- **Assignees:** the people responsible for the PR, usually you.
- **Labels:** tags such as `bug` or `documentation`, to sort PRs.

You can also connect the PR to a **project** board and a **milestone** there, if your team uses them.

## Keep PRs small

A small PR gets a faster and better review. If a PR changes more than a few hundred lines, think about splitting it into smaller PRs.

Ways to split a big change:

- **By layer:** first the backend API, then the page that uses it.
- **By step:** first a refactor with no new behavior, then the new feature on top.
- **Stacked PRs:** a chain of small PRs that build on each other ([Guide 18](18-more-topics.md)).

## After you open it

- Watch the **Checks** tab. If a check fails, click **Details** to see why, fix it, and push again.
- Answer comments ([Guide 9](09-handling-review-feedback.md)).
- Keep the description true. If the PR changes, update the description too.

## Common mistakes

- **Wrong base branch.** The PR shows commits you did not make. Click **Edit** next to the title and change the base branch.
- **Forgot to push the latest commits.** The PR shows old code. Run `git push`.
- **A huge PR with many unrelated changes.** Split it.
- **An empty description.** Fill in at least what, why and how you tested it.
- **Asking for review while checks are red.** Fix the failing checks first, unless you need help with them. If you do, say so in a comment.

## Tips

- Open the PR in the morning or early in your work day, so reviewers have time.
- Leave a comment on tricky lines yourself, before the review starts. It answers questions before they are asked.
- If the PR needs other people to do something after the merge (for example run a migration), say so clearly in the description.
