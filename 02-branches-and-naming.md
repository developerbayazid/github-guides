# 2. Branches and naming

Never work directly on `main`. Make one branch for each change.

## What a branch is

A branch is a separate line of work. When you create a branch, Git makes a new pointer that starts from your current commit. Your new commits go on that branch. `main` does not change until you merge.

```text
main:            A---B---C
                          \
feat/login-page:           D---E
```

Commits `D` and `E` are your work. `main` still ends at `C`. When PR #12 is merged, `main` gets your work.

## Why one branch per change

- Each PR stays small and easy to review.
- If one change has a problem, the others are not blocked.
- `main` always holds code that was reviewed.
- You can switch between tasks. For example, you can stop work on `feat/login-page`, fix an urgent bug on `fix/wrong-password-error`, and come back later.

## Good branch names

A good branch name has a type and a short description, in lowercase, with hyphens between words:

```text
feat/login-page            # new feature
fix/wrong-password-error   # bug fix
docs/update-readme         # documentation only
chore/add-pr-template      # setup or tooling work
refactor/split-home-page   # code change that is not a fix or a feature
```

Use the same types as your commit messages ([Guide 3](03-conventional-commits.md)), so the branch and the commits tell the same story.

Some teams also add the issue number, so the branch links to the task:

```text
feat/8-login-page
fix/23-wrong-password-error
```

## Good and bad names

| Bad name | Why it is bad | Better name |
| --- | --- | --- |
| `test` | Says nothing about the change. | `test/login-form-validation` |
| `my-branch` | Every branch is someone's branch. | `feat/login-page` |
| `Login Page` | Spaces and capital letters cause trouble in commands. | `feat/login-page` |
| `fix` | Which fix? | `fix/wrong-password-error` |
| `feat/add-the-new-login-page-with-email-and-password-and-remember-me` | Far too long to type or read. | `feat/login-page` |
| `john-work` | Names a person, not a change. | `feat/login-page` |

Rules of thumb:

- Use lowercase letters, numbers, hyphens (`-`) and one slash (`/`) after the type.
- Do not use spaces, and do not end a name with a slash or a dot.
- Keep it short: two to five words after the type.

## Step by step: create a branch for PR #12

### 1. Start from the latest main

```bash
git switch main
git pull
```

Sample output:

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Updating 3f2a1c4..8b7d9e2
Fast-forward
 README.md | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

If you skip `git pull`, your branch starts from an old `main`. That often causes conflicts later ([Guide 10](10-keeping-your-branch-up-to-date.md)).

### 2. Create the branch and move to it

```bash
git switch -c feat/login-page
```

```text
Switched to a new branch 'feat/login-page'
```

### 3. Work and commit

```bash
git add app/login/page.tsx
git commit -m "feat: add login page"
```

### 4. Push the branch to GitHub

```bash
git push -u origin feat/login-page
```

```text
Enumerating objects: 7, done.
...
To github.com:your-username/my-app.git
 * [new branch]      feat/login-page -> feat/login-page
branch 'feat/login-page' set up to track 'origin/feat/login-page'.
```

After the first push, a plain `git push` is enough, because `-u` links your local branch to the one on GitHub.

The older way to create a branch is `git checkout -b feat/login-page`. It does the same thing as `git switch -c`.

## Useful branch commands

```bash
git branch              # list local branches; * marks the one you are on
git branch -a           # also list branches on GitHub
git branch -vv          # show which remote branch each local branch tracks
git switch main         # move to another branch
git switch -            # go back to the branch you were on before
git branch -m new-name  # rename the branch you are on
git branch -d my-branch # delete a local branch that is already merged
git push origin --delete my-branch   # delete a branch on GitHub
```

Sample output of `git branch`:

```text
  main
* feat/login-page
  fix/wrong-password-error
```

The `*` shows the branch you are on now.

## Common mistakes

### I made commits on main by mistake

You have not pushed them yet. Move them to a new branch:

```bash
git switch -c feat/login-page     # the new branch keeps your commits
git switch main
git reset --hard origin/main      # put main back to how it is on GitHub
git switch feat/login-page        # continue your work here
```

Be careful: `git reset --hard` throws away uncommitted changes on `main`. Commit or stash them first.

### I have changes, but I am on the wrong branch

If you have not committed yet, take the changes with you:

```bash
git stash                         # put the changes aside
git switch -c feat/login-page     # make the right branch
git stash pop                     # bring the changes back
```

`git switch` can often carry uncommitted changes to another branch by itself. If Git refuses because of a conflict, use `git stash` as above.

### I named the branch wrong

Rename it before you push:

```bash
git branch -m feat/login-page
```

If you already pushed the old name, push the new name and delete the old one on GitHub:

```bash
git push -u origin feat/login-page
git push origin --delete feat/loginpage
```

If a PR is already open for the old branch, deleting that branch closes the PR. In that case it is easiest to keep the old name until the PR is merged.

## Tips

- Make the branch first, then start coding. It is easier than moving work later.
- Delete branches after they are merged ([Guide 12](12-after-the-merge.md)). A list of 50 old branches helps nobody.
- One branch should become one PR. If a branch starts to do two things, split it.
- Long-lived branches drift away from `main` and get many conflicts. Try to merge within a few days.
