# 10. Keeping your branch up to date

While your PR is open, other PRs may be merged into `main`. Your branch then misses those new commits. This is called being "behind" `main`.

Sometimes this does not matter. But if the same lines changed in both places, you get a merge conflict, and GitHub will not let you merge until you fix it.

## The Update branch button

If your branch is behind, the PR page may show **Update branch**. Click the arrow next to it to choose:

- **Update with merge commit:** adds the new `main` commits to your branch with a merge commit.
- **Update with rebase:** moves your commits on top of the new `main`.

Then run `git pull` on your computer so your local branch matches.

## Update from the terminal with merge

This is the simpler and safer way:

```bash
git switch main
git pull                                  # get the latest main
git switch feat/login-page
git merge main                            # bring main into your branch
git push
```

## Update from the terminal with rebase

This gives a cleaner history, because there is no merge commit:

```bash
git switch feat/login-page
git fetch origin
git rebase origin/main                    # replay your commits on top of the latest main
git push --force-with-lease               # needed because rebase rewrites your branch history
```

Only rebase a branch that you alone work on. If others pushed to the same branch, use merge instead.

`--force-with-lease` is safer than `--force`: it refuses to push if someone else pushed to the branch since your last fetch. Your ruleset blocks force pushes on `main`, but force pushing your own feature branch is fine.

## Fix a merge conflict

When Git cannot combine two changes, it marks the file like this:

```text
<<<<<<< HEAD
<h2>Log in</h2>
=======
<h2>Sign in</h2>
>>>>>>> main
```

- The part between `<<<<<<<` and `=======` is your version.
- The part between `=======` and `>>>>>>>` is the other version.

To fix it:

1. Open the file and choose the right text. You can keep one side, the other side, or mix both.
2. Delete the three marker lines.
3. Save the file, then:

```bash
git add app/login/page.tsx
git commit                  # if you were merging
git rebase --continue       # if you were rebasing (instead of git commit)
git push                    # or git push --force-with-lease after a rebase
```

To stop and go back to how things were:

```bash
git merge --abort
git rebase --abort
```

For small conflicts you can also click **Resolve conflicts** on the PR page and edit the file in the browser.

## Avoid conflicts

- Keep PRs small and merge them quickly.
- Update your branch from `main` often.
- Talk to your team when two people need to change the same file.
