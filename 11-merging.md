# 11. Merging

Merging is the last step of a PR: your commits go into `main`. This guide explains how to check that a PR is ready, the three ways to merge, and what each one does to the history of `main`.

The example is PR #12, "feat: add login page", on the branch `feat/login-page` in the sample repo `my-app`.

## Before you merge

Check the merge box at the bottom of the Conversation tab:

- All required checks are green.
- The required approvals are there.
- All conversations are resolved.
- There are no conflicts.
- The description and checkboxes are up to date.

If something is missing, the merge button is grey and GitHub lists what is missing, for example "Review required" or "Some checks were not successful". Your branch rules decide which of these are required ([Guide 6](06-protecting-branches.md)).

### Check from the terminal

```bash
gh pr view 12
gh pr checks 12
```

Sample output of `gh pr view 12`, shortened:

```text
feat: add login page #12
Open • your-username wants to merge 3 commits into main from feat/login-page
Reviewers: reviewer-username (Approved)
...
```

## The three merge options

| Option | What happens on `main` | Good for |
| --- | --- | --- |
| Create a merge commit | All your branch commits stay, plus one extra merge commit. | Keeping the full history of each commit. |
| Squash and merge | All your commits become one single commit. | Clean history: one PR, one commit. |
| Rebase and merge | Your commits are copied on top of `main` one by one, with no merge commit. | Clean history when every commit is already neat. |

The repo owner chooses which options are allowed in **Settings > General > Pull Requests**.

For small PRs, squash and merge is a good default. `main` then gets one clean commit like `feat: add login page (#12)`.

To choose an option on GitHub, click the arrow on the right side of the green merge button. The button then shows the name of the option you picked.

## What main looks like after each option

Say PR #12 has three commits on `feat/login-page`:

```text
8b7d9e0 fix: show an error for a wrong password
5c2e1f7 style: tidy login form spacing
3f2a1c4 feat: add login page
```

And `main` already has these commits:

```text
c41e2b9 fix: correct footer links (#11)
7a90d13 feat: add signup page (#10)
```

Here is `git log --oneline --graph` on `main` after each merge option.

### Create a merge commit

```text
*   e93a7b2 Merge pull request #12 from your-username/feat/login-page
|\
| * 8b7d9e0 fix: show an error for a wrong password
| * 5c2e1f7 style: tidy login form spacing
| * 3f2a1c4 feat: add login page
|/
* c41e2b9 fix: correct footer links (#11)
* 7a90d13 feat: add signup page (#10)
```

Every commit stays, and the merge commit joins the two lines. You can see exactly which commits came from which PR. With many PRs, the graph becomes busy.

### Squash and merge

```text
* a1f6c08 feat: add login page (#12)
* c41e2b9 fix: correct footer links (#11)
* 7a90d13 feat: add signup page (#10)
```

The three commits become one. The history is a simple straight line, one commit per PR. The small commits are still visible on the PR page on GitHub, but not in `main`'s history.

### Rebase and merge

```text
* 0d3b8e5 fix: show an error for a wrong password
* 9f4a2c1 style: tidy login form spacing
* 6e7c3d2 feat: add login page
* c41e2b9 fix: correct footer links (#11)
* 7a90d13 feat: add signup page (#10)
```

The three commits are copied on top of `main` with new IDs. The history is a straight line, but every small commit is there, including "style: tidy login form spacing". Use this only when each commit is clean and makes sense alone.

### Which one should you choose?

- **Working alone, or a small team:** squash and merge. It is simple, and the PR title becomes the commit message.
- **You want to keep each commit, for example to undo one small step later:** create a merge commit.
- **Your team writes clean commits and wants a straight line:** rebase and merge.

Whatever you choose, use the same option every time, so the history is easy to read.

## The commit message fields

When you click merge, GitHub shows two boxes:

- **Commit message:** the first line (the title) of the commit on `main`.
- **Extended description:** the body of the commit, under the title.

For a merge commit, GitHub fills in `Merge pull request #12 from your-username/feat/login-page` as the title by default. If you want `main` to follow Conventional Commits, put the Conventional Commits line in the title and the merge line in the description:

```text
Commit message:        feat: add login page
Extended description:  Merge pull request #12 from your-username/feat/login-page
```

For **Squash and merge**, GitHub usually fills the title with the PR title and the PR number, and the description with the list of commits. Check both boxes before you confirm.

Good and bad squash commit titles:

| Bad | Good |
| --- | --- |
| `Feat/login page (#12)` | `feat: add login page (#12)` |
| `Update page.tsx (#12)` | `feat: add login page (#12)` |
| `fixes (#12)` | `fix: show an error for a wrong password (#12)` |

Tip: write a good PR title in the Conventional Commits format from the start ([Guide 4](04-opening-a-pull-request.md)). Then the squash title is right with no editing.

You can also clean up the extended description. A long list like "wip", "fix typo", "fix again" adds nothing to `main`. A short summary of the change is better.

## Merge from the terminal

```bash
gh pr merge 12 --squash --delete-branch
gh pr merge 12 --merge
gh pr merge 12 --rebase
```

`--delete-branch` deletes the branch on GitHub and on your computer after the merge, and switches you to the default branch.

You can set the commit title and body with `--subject` and `--body`:

```bash
gh pr merge 12 --squash --subject "feat: add login page (#12)" --body "Adds a login page with email and password, and error messages for wrong input."
```

If you run `gh pr merge 12` with no options, the CLI asks you which method to use.

## Auto-merge

If the repo allows it (**Settings > General > Allow auto-merge**) and the branch has rules such as required checks or approvals, you can click **Enable auto-merge**. GitHub then merges the PR by itself as soon as every rule is met.

From the terminal:

```bash
gh pr merge 12 --auto --squash
```

This is useful when you are waiting for a slow check or a last approval. You do not need to come back and click the button.

To cancel it, click **Disable auto-merge** on the PR, or run:

```bash
gh pr merge 12 --disable-auto
```

If someone pushes new commits after you turn on auto-merge, GitHub still waits for all rules to pass again before it merges.

## Common mistakes

- **Merging with the default title when you wanted Conventional Commits.** Read the commit message box every time.
- **Using rebase and merge with messy commits.** "wip" and "fix typo" end up in `main` forever. Use squash instead, or tidy your commits first ([Guide 18](18-more-topics.md)).
- **Merging before the checks finish.** If your branch rules do not require checks, GitHub may let you merge while they are still running. Wait for them.
- **Forgetting to delete the branch.** Old branches pile up and confuse people. See [Guide 12](12-after-the-merge.md).
- **Mixing merge options in one repo.** The history becomes hard to read. Pick one and allow only that one in the settings.

## Tips

- In **Settings > General > Pull Requests**, you can untick the merge options your team does not use. Then nobody can pick the wrong one by mistake.
- For squash merging, you can set the default commit message to **Default to pull request title** in the same settings ([Guide 13](13-team-setup.md)).
- After merging, check `main` and the deploy, if your project deploys from `main` ([Guide 12](12-after-the-merge.md)).
