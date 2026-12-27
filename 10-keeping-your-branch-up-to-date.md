# 10. Keeping your branch up to date

While your PR is open, other PRs may be merged into `main`. Your branch then misses those new commits. This is called being "behind" `main`.

Sometimes this does not matter. But if the same lines changed in both places, you get a merge conflict, and GitHub will not let you merge until you fix it.

The example is PR #12, "feat: add login page", on the branch `feat/login-page` in the sample repo `my-app`.

## A picture of the problem

You created `feat/login-page` when `main` had commits A and B. While you worked, a teammate merged commit C into `main`:

```text
main:              A---B---C
                        \
feat/login-page:         D---E
```

Your branch has D and E, but not C. To stay up to date, you bring C into your branch, with a merge or a rebase.

## How to see if your branch is behind

On GitHub, the merge box on the PR may say **This branch is out-of-date with the base branch**.

In the terminal:

```bash
git fetch origin
git status
```

Sample output when you are on `main` and it is behind:

```text
On branch main
Your branch is behind 'origin/main' by 3 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)
```

To see which commits are on `main` but not on your branch:

```bash
git log --oneline feat/login-page..origin/main
```

```text
c41e2b9 fix: correct footer links (#11)
7a90d13 feat: add signup page (#10)
```

## The Update branch button

If your branch is behind, the PR page may show **Update branch**. Click the arrow next to it to choose:

- **Update with merge commit:** adds the new `main` commits to your branch with a merge commit.
- **Update with rebase:** moves your commits on top of the new `main`.

Then run `git pull` on your computer so your local branch matches. After **Update with rebase**, your branch history was rewritten, so a plain `git pull` may fail. Use this instead:

```bash
git fetch origin
git reset --hard origin/feat/login-page   # make your local branch match GitHub
```

Only do this if you have no local work that is not pushed yet, because `reset --hard` throws away local changes.

The button only works when there is no conflict. If there is a conflict, you fix it in the terminal or with **Resolve conflicts** (see below).

## Update from the terminal with merge

This is the simpler and safer way:

```bash
git switch main
git pull                                  # get the latest main
git switch feat/login-page
git merge main                            # bring main into your branch
git push
```

After a merge, the picture looks like this. M is the merge commit:

```text
main:              A---B---C
                        \   \
feat/login-page:         D---E---M
```

Good points of merge:

- It never rewrites history, so it is safe on a branch that other people also use.
- A normal `git push` works.

The downside is an extra merge commit on your branch. If your team uses **Squash and merge**, this does not matter, because the whole PR becomes one commit on `main` ([Guide 11](11-merging.md)).

## Update from the terminal with rebase

This gives a cleaner history, because there is no merge commit:

```bash
git switch feat/login-page
git fetch origin
git rebase origin/main                    # replay your commits on top of the latest main
git push --force-with-lease               # needed because rebase rewrites your branch history
```

After a rebase, the picture looks like this. D' and E' are new copies of your commits:

```text
main:              A---B---C
                            \
feat/login-page:             D'---E'
```

Sample output of a rebase with no conflicts:

```text
Successfully rebased and updated refs/heads/feat/login-page.
```

Only rebase a branch that you alone work on. If others pushed to the same branch, use merge instead.

`--force-with-lease` is safer than `--force`: it refuses to push if someone else pushed to the branch since your last fetch. If your branch rules block force pushes on `main`, that is good, but force pushing your own feature branch is fine.

### Merge or rebase: which one?

| | Merge | Rebase |
| --- | --- | --- |
| Rewrites history | No | Yes |
| Safe on a shared branch | Yes | No |
| Needs a force push | No | Yes |
| History on the branch | Has merge commits | Straight line |
| Good for | Beginners, shared branches | Your own branch, clean history |

If you are not sure, use merge.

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

During a rebase the two sides swap places: `HEAD` is the `main` side, and your commit is the other side. Read the labels on the marker lines to see which side is which.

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

### A worked conflict, step by step

A teammate merged PR #10 into `main`. It changed the heading in `app/login/page.tsx` to "Sign in". Your branch changed the same line to "Log in".

**1. Start the merge.**

```bash
git switch feat/login-page
git fetch origin
git merge origin/main
```

```text
Auto-merging app/login/page.tsx
CONFLICT (content): Merge conflict in app/login/page.tsx
Automatic merge failed; fix conflicts and then commit the result.
```

**2. See which files have conflicts.**

```bash
git status
```

```text
On branch feat/login-page
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
	modified:   app/signup/page.tsx

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   app/login/page.tsx
```

`both modified` means both sides changed this file in the same place. The files under **Changes to be committed** merged without problems.

**3. Open the file and fix it.** You and your teammate agree on "Log in". You change:

```text
<<<<<<< HEAD
<h2>Log in</h2>
=======
<h2>Sign in</h2>
>>>>>>> origin/main
```

to:

```text
<h2>Log in</h2>
```

**4. Check that no markers are left.**

```bash
git diff --check
```

If this prints nothing, there are no marker lines left. You can also search for them:

```bash
grep -rn "<<<<<<<\|>>>>>>>" app/
```

**5. Mark the file as fixed and finish.**

```bash
git add app/login/page.tsx
git commit                 # Git fills in a merge message for you
git push
```

**6. Test the app again.** A conflict can be fixed in the text but still break the code. Run the app and the tests before you ask for review.

```bash
npm run build
npm test
```

## Common mistakes

- **Leaving marker lines in the file.** The build may fail, or the markers may show on the page. Always run `git diff --check` before you commit.
- **Using `git push --force` instead of `--force-with-lease`.** Plain `--force` can delete a teammate's commits without warning.
- **Rebasing a branch that others use.** Their copies no longer match, and they get confusing errors. Use merge on shared branches.
- **Picking one side without reading the other.** Often the right answer mixes both changes.
- **Updating your branch right before merge only.** The longer you wait, the bigger the conflicts. Update often.

## Avoid conflicts

- Keep PRs small and merge them quickly.
- Update your branch from `main` often.
- Talk to your team when two people need to change the same file.

## Tips

- Many editors, like VS Code, show buttons such as **Accept Current Change**, **Accept Incoming Change** and **Accept Both Changes** above each conflict. They save time, but still read the result.
- If a merge or rebase goes wrong and you feel lost, run `git merge --abort` or `git rebase --abort`. You are back where you started.
- To make `git pull` rebase by default on your own machine, you can run `git config --global pull.rebase true`. Only do this if you understand rebase.
