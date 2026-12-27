# 16. PR workflow commands cheat sheet

All the commands from these guides in one place, in the order you use them.

## Start a change

```bash
git switch main                          # go to main
git pull                                 # get the latest main
git switch -c feat/short-name            # create a branch and move to it
git checkout -b feat/short-name          # older way to do the same
```

## Save your work

```bash
git status                               # see what changed
git diff                                 # see the changes line by line
git add path/to/file                     # stage one file
git add .                                # stage everything
git commit -m "feat: add short description"
git commit --amend                       # fix the last commit message (before you push)
git log --oneline                        # list commits, one per line
```

## Push and open a PR

```bash
git push -u origin feat/short-name       # first push of the branch
git push                                 # later pushes
gh pr create --base main --fill          # open a PR from the terminal
gh pr create --draft                     # open it as a draft
gh pr ready                              # mark a draft as ready for review
gh pr view --web                         # open the PR in the browser
```

## See PRs and checks

```bash
gh pr list                               # open PRs in this repo
gh pr status                             # your PRs and PRs waiting for your review
gh pr view 12                            # details of PR #12
gh pr checks 12                          # check results of PR #12
gh pr diff 12                            # the changes in PR #12
```

## Review someone else's PR

```bash
gh pr checkout 12                        # get PR #12 locally to test it
gh pr review 12 --comment -b "Looks good, one question in the code."
gh pr review 12 --approve
gh pr review 12 --request-changes -b "Please handle an empty password."
gh pr comment 12 -b "@coderabbitai review"  # ask CodeRabbit for a review
```

## Fix review comments

```bash
git add path/to/file
git commit -m "fix: describe the fix"
git push
git pull                                 # after applying a suggestion on GitHub
```

## Stay up to date with main

```bash
# with merge
git switch main && git pull
git switch feat/short-name
git merge main
git push

# with rebase (only on your own branch)
git fetch origin
git rebase origin/main
git push --force-with-lease

# during a conflict
git status                               # see which files have conflicts
git add path/to/file                     # after you fix a file
git commit                               # finish a merge
git rebase --continue                    # or continue a rebase
git merge --abort                        # give up the merge
git rebase --abort                       # give up the rebase
```

## Tidy your commits (your own branch only)

```bash
git rebase -i HEAD~3                     # reword, squash or fixup the last 3 commits
git commit --fixup <commit-sha>          # make a fix for an older commit
git rebase -i --autosquash origin/main   # put fix commits in the right place
git push --force-with-lease
```

## Merge and clean up

```bash
gh pr merge 12 --squash --delete-branch  # squash and merge, then delete the branch
gh pr merge 12 --merge                   # create a merge commit
gh pr merge 12 --rebase                  # rebase and merge
gh pr merge 12 --auto --squash           # merge by itself when the rules are met

git switch main
git pull
git branch -d feat/short-name            # delete the merged local branch
git branch -D feat/short-name            # force delete (for example after a squash merge)
git fetch --prune                        # forget branches deleted on GitHub
```

## Work on a fork

```bash
gh repo fork original-owner/project --clone   # fork, clone and add upstream
git remote add upstream <original-repo-url>   # or add upstream by hand
git remote -v                                 # check origin and upstream
git fetch upstream                            # get the original repo's changes
git merge upstream/main                       # bring them into your branch
git push origin main                          # update your fork
gh repo sync your-username/project            # sync your fork from the terminal
```

## Undo

```bash
git restore path/to/file                 # throw away changes to a file (not staged)
git restore --staged path/to/file        # unstage a file
git reset --soft HEAD~1                  # undo the last commit, keep the changes (before you push)
git revert <commit-sha>                  # undo a pushed commit with a new commit
git revert -m 1 <merge-commit-sha>       # undo a merge commit
```

## GitHub CLI setup

```bash
gh auth login                            # sign in to GitHub once
gh auth status                           # check you are signed in
gh repo view --web                       # open the repo in the browser
```
