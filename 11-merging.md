# 11. Merging

## Before you merge

Check the merge box at the bottom of the Conversation tab:

- All required checks are green.
- The required approvals are there.
- All conversations are resolved.
- There are no conflicts.
- The description and checkboxes are up to date.

## The three merge options

| Option | What happens on `main` | Good for |
| --- | --- | --- |
| Create a merge commit | All your branch commits stay, plus one extra merge commit. | Keeping the full history of each commit. |
| Squash and merge | All your commits become one single commit. | Clean history: one PR, one commit. |
| Rebase and merge | Your commits are copied on top of `main` one by one, with no merge commit. | Clean history when every commit is already neat. |

The repo owner chooses which options are allowed in **Settings > General > Pull Requests**.

For small PRs, squash and merge is a good default. `main` then gets one clean commit like `feat: add login page (#12)`.

## The commit message fields

When you click merge, GitHub shows two boxes:

- **Commit message:** the first line (the title) of the commit on `main`.
- **Extended description:** the body of the commit, under the title.

For a merge commit, GitHub fills in `Merge pull request #12 from your-username/feat/login-page` as the title by default. If you want `main` to follow Conventional Commits, put the Conventional Commits line in the title and the merge line in the description:

```text
Commit message:        feat: add login page
Extended description:  Merge pull request #12 from your-username/feat/login-page
```

## Merge from the terminal

```bash
gh pr merge 12 --squash --delete-branch
gh pr merge 12 --merge
gh pr merge 12 --rebase
```

## Auto-merge

If the repo allows it (**Settings > General > Allow auto-merge**) and the branch has rules such as required checks or approvals, you can click **Enable auto-merge**. GitHub then merges the PR by itself as soon as every rule is met.
