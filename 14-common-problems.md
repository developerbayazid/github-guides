# 14. Common problems and fixes

| Problem | Why it happens | Fix |
| --- | --- | --- |
| PR template does not show | It is not on the default branch yet. | Merge the template into `main` first ([Guide 5](05-pr-templates.md)). |
| Cannot approve my own PR | GitHub does not allow it. | Use 0 required approvals when you work alone ([Guide 6](06-protecting-branches.md)). |
| Push to `main` is rejected | Your branch rules are working. | Make a branch and a PR. |
| Merge button is grey | A rule is not met yet. | Read the merge box: it lists what is missing, such as a review or a check. |
| Status check is not in the ruleset list | The check has not run in the repo recently. | Open a PR so it runs once, then add it. |
| AI review did not start | The app did not start by itself, or the plan limit is used up. | Comment `@coderabbitai review`, and check your plan's limit. |
| Copilot review is missing | Your Copilot plan does not include code review. | Use another reviewer, or change the plan. |
| Comment marked Outdated | The code under it changed. | Check it, then reply and resolve. |
| Resolved but not replied | Others cannot see what you did. | Reply first, then resolve. |
| "This branch has conflicts" | The same lines changed in `main` and in your branch. | Update your branch and fix the conflict ([Guide 10](10-keeping-your-branch-up-to-date.md)). |
| Push rejected after a rebase | Rebase rewrote your branch history. | `git push --force-with-lease` on your own feature branch. |
| Merge title is not in Conventional Commits format | GitHub filled in its default title. | Edit the Commit message box before you confirm the merge ([Guide 11](11-merging.md)). |
| `git branch -d` says the branch is not merged | After a squash merge, the commits on `main` are new ones. | If the PR is merged, use `git branch -D`. |
| Opening a new PR for each fix | Not needed. | Push more commits to the same branch. |
| Committed a password or key | It is now in the history. | Change the password or key at once, then remove it from the code. Removing it from the code alone is not enough. |
