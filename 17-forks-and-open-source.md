# 17. Forks and contributing to other people's repos

When you do not have write access to a repo, for example an open source project, you cannot push a branch to it. Instead you work on a **fork**: your own copy of the repo under your account. You then open a PR from your fork to the original repo.

The original repo is often called **upstream**. Your fork is called **origin**.

## 1. Read the project's rules first

Look for these files in the repo:

- `README.md`: what the project is and how to run it.
- `CONTRIBUTING.md`: how the project wants you to work (branch names, commit style, tests).
- `CODE_OF_CONDUCT.md`: how to behave in the project.
- Issue labels like `good first issue` or `help wanted`: tasks that are good for new contributors.

For a big change, open an issue first and ask if the maintainers want it. This saves you from work that may not be accepted.

## 2. Fork and clone

On GitHub, click **Fork**, then **Create fork**. Then:

```bash
git clone git@github.com:your-username/project.git
cd project
git remote add upstream git@github.com:original-owner/project.git
git remote -v      # check: origin is your fork, upstream is the original
```

With the GitHub CLI, one command does all of this:

```bash
gh repo fork original-owner/project --clone
```

## 3. Make your change on a branch

```bash
git switch main
git pull upstream main             # get the latest code from the original repo
git switch -c fix/typo-in-readme
# ... edit, commit ...
git push -u origin fix/typo-in-readme   # push to your fork
```

## 4. Open the PR

On your fork's page, click **Compare & pull request**. Check that:

- **base repository** is the original repo, and **base** is its `main`.
- **head repository** is your fork, and **compare** is your branch.

Keep **Allow edits by maintainers** ticked. Then the maintainers can push small fixes to your branch.

If the project uses GitHub Actions, a maintainer may need to approve the checks before they run on a PR from a first-time contributor.

## 5. Keep your fork up to date

On your fork's page, click **Sync fork**, then **Update branch**. Or from the terminal:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

With the GitHub CLI: `gh repo sync your-username/project`.

To update your PR branch after that, follow [Guide 10](10-keeping-your-branch-up-to-date.md), using `upstream/main` in place of `origin/main`.

## 6. Be a good contributor

- Keep each PR small and about one thing.
- Follow the project's style, even if you prefer another.
- Be patient. Maintainers are often volunteers.
- Answer review comments politely ([Guide 9](09-handling-review-feedback.md)).
