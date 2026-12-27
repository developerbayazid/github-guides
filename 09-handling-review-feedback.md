# 9. Handling review feedback

This guide is for the author: the person who opened the PR.

Getting comments on your code is normal. Even very experienced developers get many review comments. A comment is about the code, not about you. The goal is the same for you and the reviewer: good code in `main`.

The example is PR #12, "feat: add login page", on the branch `feat/login-page` in the sample repo `my-app`.

## Read each comment

Open each comment and decide: is it right, partly right, or wrong? Reviewers, and AI reviewers most of all, can be wrong.

A simple way to sort them:

| Type of comment | What to do |
| --- | --- |
| A real bug or a `blocking:` comment | Fix it before merging. |
| A good idea that fits this PR | Fix it now. |
| A good idea that is too big for this PR | Reply, and open an issue for later. |
| A `nit:` | Fix it if it is quick. It is fine to say "I'll leave this one". |
| A `question:` | Answer it. If the question shows the code is unclear, also make the code clearer. |
| A comment you think is wrong | Reply politely and explain why (see "When you disagree" below). |

Read all the comments once before you change anything. Two comments may ask for the same thing, or ask for opposite things.

## Fix with new commits

Fix the problem on the same branch and push. Do not open a new PR.

```bash
git switch feat/login-page
git pull                                       # get any commits pushed by others or by GitHub
# ... edit the file ...
git add app/login/page.tsx
git commit -m "fix: show an error for a wrong password"
git push
```

Sample output of the push:

```text
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Writing objects: 100% (5/5), 612 bytes | 612.00 KiB/s, done.
To github.com:your-username/my-app.git
   3f2a1c4..8b7d9e0  feat/login-page -> feat/login-page
```

The PR updates by itself, and the new commit appears in the timeline.

### One commit per fix, or one for all?

Both are fine. Many people make one commit for each comment, so the reviewer can see exactly what changed. If your team uses **Squash and merge**, the small commits become one commit on `main` anyway ([Guide 11](11-merging.md)).

## Apply a suggestion

If a reviewer used a suggestion block ([Guide 7](07-code-review-for-reviewers.md)), you can apply it on GitHub:

- **Commit suggestion:** applies that one change as a new commit.
- **Add suggestion to batch:** collects several suggestions, then commits them all at once.

To batch several suggestions:

1. In **Files changed**, click **Add suggestion to batch** on each suggestion you want.
2. Click **Commit suggestions** at the top.
3. Write a commit message, for example `fix: apply review suggestions`, and commit.

After that, run `git pull` on your computer so your local branch has the new commit. If you forget, your next `git push` is rejected:

```text
 ! [rejected]        feat/login-page -> feat/login-page (fetch first)
error: failed to push some refs to 'github.com:your-username/my-app.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally.
```

Fix it with `git pull`, then `git push` again.

## Reply, then resolve

- **Reply:** answer the reviewer. Say what you did: "Fixed in the latest commit" or "Kept as is, because ...". It helps people who read the PR later.
- **Resolve:** mark the thread as done. GitHub folds it. Resolve only after the problem is really handled.

Reply first, then resolve.

In some teams, the reviewer resolves the thread, not the author. Follow your team's habit.

### Good and bad replies

| Bad reply | Why it is bad | Good reply |
| --- | --- | --- |
| (no reply, thread resolved) | Nobody knows what you did. | "Fixed in 8b7d9e0. Empty passwords now show 'Please enter your password'." |
| "Done." | Done what? Where? | "Done. I moved the check into `validateLogin()` so the signup page can use it too." |
| "No, this is fine." | Sounds rude and gives no reason. | "I kept it as is, because the API already trims spaces. Happy to change it if you still think it is needed." |
| "OK I'll fix it later." | "Later" often means never. | "Good idea, but it is bigger than this PR. I opened issue #15 for it." |
| "Sorry sorry, my mistake!!" | No need to apologise for normal review comments. | "Good catch, thanks. Fixed." |

Tip: copy the short commit hash into your reply. GitHub turns it into a link to that commit.

## When you disagree

Explain your reason politely and give facts. If you still disagree, ask a third person or talk on a call. Write the final decision in the thread.

Useful phrases:

- "I see your point. I chose X because ... What do you think?"
- "I tried that, but it broke Y. Here is the error: ..."
- "Can we keep it as is for this PR and discuss it in issue #15?"

## Outdated comments

When you push a commit that changes the lines a comment was on, GitHub marks that comment **Outdated** and folds it. It does not mean the comment was resolved or wrong. It only means the code under it has changed. Open it and check that your fix really answers it.

## Ask for another review

After fixing, ask for another look:

- For a person: click the circular arrows icon next to their name under **Reviewers**.
- For an AI review app: ask it again. For CodeRabbit, comment `@coderabbitai review`. Free plans may limit how many reviews you get.

From the terminal you can ask a person again with:

```bash
gh pr edit 12 --add-reviewer reviewer-username
```

Then update the PR description and tick the checkboxes that are now true.

## A worked example from start to finish

1. A reviewer leaves three comments on PR #12: one `blocking:`, one `nit:` and one `question:`.
2. You read all three. The blocking one is right. The nit is quick. The question shows a function name is unclear.
3. You fix the bug and rename the function, then push two commits.
4. You reply to each comment with what you did and the commit hash.
5. You resolve the three threads.
6. You click the re-request icon next to the reviewer's name.
7. The reviewer approves, and you can merge ([Guide 11](11-merging.md)).

## Common mistakes

- **Opening a new PR for each fix.** Push to the same branch instead.
- **Resolving threads without replying.** Reviewers cannot see what you did.
- **Force pushing after the review started without saying so.** It can hide what changed. If you rebase, add a short comment like "Rebased on main, no code changes".
- **Taking comments personally.** The comment is about the code.
- **Fixing things nobody asked for in the same PR.** It makes the second review harder. Do it in a new PR.

## Tips

- Answer reviews quickly, while the reviewer still remembers the code.
- If there are many comments, fix the blocking ones first.
- Say thank you. Reviewers spend their time to help you.
