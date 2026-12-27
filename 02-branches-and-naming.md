# 2. Branches and naming

Never work directly on `main`. Make one branch for each change.

## Why one branch per change

- Each PR stays small and easy to review.
- If one change has a problem, the others are not blocked.
- `main` always holds code that was reviewed.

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

## Commands

```bash
git switch main
git pull                             # get the latest main first
git switch -c feat/login-page        # create the branch and move to it
# ... edit files and commit ...
git push -u origin feat/login-page   # first push of the branch
```

After the first push, a plain `git push` is enough, because `-u` links your local branch to the one on GitHub.

The older way to create a branch is `git checkout -b feat/login-page`. It does the same thing as `git switch -c`.

## Useful branch commands

```bash
git branch              # list local branches; * marks the one you are on
git branch -a           # also list branches on GitHub
git switch main         # move to another branch
git branch -d my-branch # delete a local branch that is already merged
```
