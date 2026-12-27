# GitHub guides: from pull request to code review

A step-by-step guide to working with pull requests on GitHub, written in plain, simple English.

It covers the whole journey: creating a branch, writing commits, opening a pull request, reviewing code (by people and by AI), fixing feedback, merging, protecting branches, and setting up a repo for a team. Every guide has real commands you can copy.

## Who this is for

- Developers who are new to pull requests and code review.
- Solo developers who want a clean, safe workflow.
- Teams that want to agree on one way of working.

## The example used in these guides

The guides use one sample project to keep things concrete: a repo called `my-app`, and a pull request #12, "feat: add login page", on the branch `feat/login-page`.

## Contents

Read the guides in order the first time. Later, jump to the part you need.

### The pull request workflow

1. [What a pull request is](01-what-is-a-pull-request.md): the parts of a PR and the full PR lifecycle.
2. [Branches and naming](02-branches-and-naming.md): one branch per change, good names and branch commands.
3. [Conventional Commits](03-conventional-commits.md): the commit message format, types, scopes and tips.
4. [Opening a pull request](04-opening-a-pull-request.md): titles, descriptions, linking issues, drafts and reviewers.
5. [PR templates](05-pr-templates.md): where the template lives, why it must be on `main`, and how to fill it in.
6. [Protecting branches with rules](06-protecting-branches.md): every rule, rulesets and classic branch protection, set up click by click.

### Code review

7. [Code review: how to review a PR](07-code-review-for-reviewers.md): what to check, suggestions, comment labels and finishing a review.
8. [AI code review](08-ai-code-review.md): AI review apps, Copilot review, and authorizing vs installing an app.
9. [Handling review feedback](09-handling-review-feedback.md): fixing, applying suggestions, replying, resolving and re-requesting review.

### Merging

10. [Keeping your branch up to date](10-keeping-your-branch-up-to-date.md): Update branch, merge vs rebase, and fixing conflicts.
11. [Merging](11-merging.md): the three merge options, the commit message fields and auto-merge.
12. [After the merge](12-after-the-merge.md): cleaning up branches and undoing a merged PR.

### Teams, forks and more

13. [Setting up a repo for a team](13-team-setup.md): organization, teams, roles, CODEOWNERS, CI, rules, merge options, templates, environments and security.
14. [Common problems and fixes](14-common-problems.md): what goes wrong and how to fix it.
15. [Checklists](15-checklists.md): author, reviewer and solo repo setup checklists.
16. [PR workflow commands cheat sheet](16-pr-workflow-commands.md): every git and gh command from these guides, in order.
17. [Forks and contributing to other people's repos](17-forks-and-open-source.md): forking, upstream, opening a PR from a fork, and syncing.
18. [More topics](18-more-topics.md): `.gitignore` and secrets, signed commits, tidying commits, stacked PRs and merge queues.

### Quick references

- [Pull requests and code review on one page](pull-request-and-code-review-guide.md): a short version of guides 1 to 12, for a quick read.
- [GitHub cheat sheet](github-cheat-sheet.md): everyday Git and GitHub commands, from setup and SSH keys to deploying to a server.

## A note on GitHub plans

Some features depend on your GitHub plan, for example branch rules and draft pull requests in private repos. The guides point this out where it matters. GitHub changes its plans from time to time, so check GitHub's own docs if something is missing in your account.

## License

These guides are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can share and adapt them for any purpose, as long as you give credit and link to the license. See [LICENSE](LICENSE).
