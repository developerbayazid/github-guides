# 9. Handling review feedback

This guide is for the author: the person who opened the PR.

## Read each comment

Open each comment and decide: is it right, partly right, or wrong? Reviewers, and AI reviewers most of all, can be wrong.

## Fix with new commits

Fix the problem on the same branch and push. Do not open a new PR.

```bash
git add app/login/page.tsx
git commit -m "fix: show an error for a wrong password"
git push
```

The PR updates by itself, and the new commit appears in the timeline.

## Apply a suggestion

If a reviewer used a suggestion block ([Guide 7](07-code-review-for-reviewers.md)), you can apply it on GitHub:

- **Commit suggestion:** applies that one change as a new commit.
- **Add suggestion to batch:** collects several suggestions, then commits them all at once.

After that, run `git pull` on your computer so your local branch has the new commit.

## Reply, then resolve

- **Reply:** answer the reviewer. Say what you did: "Fixed in the latest commit" or "Kept as is, because ...". It helps people who read the PR later.
- **Resolve:** mark the thread as done. GitHub folds it. Resolve only after the problem is really handled.

Reply first, then resolve.

In some teams, the reviewer resolves the thread, not the author. Follow your team's habit.

## When you disagree

Explain your reason politely and give facts. If you still disagree, ask a third person or talk on a call. Write the final decision in the thread.

## Outdated comments

When you push a commit that changes the lines a comment was on, GitHub marks that comment **Outdated** and folds it. It does not mean the comment was resolved or wrong. It only means the code under it has changed. Open it and check that your fix really answers it.

## Ask for another review

After fixing, ask for another look:

- For a person: click the circular arrows icon next to their name under **Reviewers**.
- For an AI review app: ask it again. For CodeRabbit, comment `@coderabbitai review`. Free plans may limit how many reviews you get.

Then update the PR description and tick the checkboxes that are now true.
