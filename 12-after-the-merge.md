# 12. After the merge

## Delete the branch

On GitHub, click **Delete branch** on the merged PR. To make GitHub do this every time, turn on **Settings > General > Automatically delete head branches**.

Then clean up on your computer:

```bash
git switch main
git pull                                   # get the merged code
git branch -d feat/login-page   # delete the local branch
git fetch --prune                          # forget branches that were deleted on GitHub
```

`git branch -d` only deletes a branch that is merged. After a squash merge, Git may say the branch is not merged, because the commits on `main` are new ones. If you are sure the PR is merged, use `git branch -D` to delete it anyway.

## Check the result

- Open `main` on GitHub and check that your commit is there.
- If the project deploys from `main`, check that the deploy worked and the site looks right.
- If the PR closed an issue, check that the issue is closed.

## Undo a merged PR

Do not rewrite `main`. Instead, open the merged PR and click **Revert**. GitHub creates a new PR that undoes the change. Review and merge that PR like any other.

From the terminal:

```bash
git switch main
git pull
git switch -c revert/login-page
git revert <commit-sha>       # creates a new commit that undoes the old one
git push -u origin revert/login-page
```

If the commit you are undoing is a merge commit, add `-m 1`: `git revert -m 1 <commit-sha>`. This tells Git to keep the `main` side.
