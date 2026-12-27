# 15. Checklists

## Author checklist (every PR)

1. `git switch main` and `git pull`.
2. `git switch -c <type>/<short-name>`.
3. Make small commits in Conventional Commits format.
4. Run the project and test the change.
5. `git push -u origin <branch>`.
6. Open the PR into `main` with a Conventional Commits title.
7. Fill in every template section honestly. Link the issue with `Closes #<number>`.
8. Wait for the checks (build, tests, preview deploy) to pass.
9. Ask for review: a teammate, an AI review app, or both.
10. Read each comment and decide if it is right.
11. Fix with new commits on the same branch and push.
12. Reply to each comment, then resolve it.
13. Update the branch if it is behind `main`, and fix any conflicts.
14. Re-request review if the changes were big.
15. Update the PR description and checkboxes.
16. Choose the merge option and write a clear commit title.
17. Delete the branch on GitHub and locally, then `git pull` on `main`.

## Reviewer checklist

1. Read the title and description. Understand the goal.
2. Check that the checks passed.
3. Run it locally if needed: `gh pr checkout <number>`.
4. Read every file in Files changed and tick Viewed.
5. Check that it works, is correct, is safe, is clear and is tested.
6. Label your comments: `blocking:`, `suggestion:`, `question:`, `nit:`, `praise:`.
7. Use suggestion blocks for small fixes.
8. Finish with Comment, Approve or Request changes.
9. Review again when the author asks.

## Repo setup checklist (solo)

1. Protect `main` with a ruleset: require a PR, 0 approvals, block force pushes, restrict deletions, empty bypass list.
2. Add `.github/pull_request_template.md` and merge it into `main`.
3. If you use an AI review app, install it on this repo only.
4. Turn on **Automatically delete head branches**.

For a team, use the checklist at the end of [Guide 13](13-team-setup.md).
