# 7. Code review: how to review a PR

This guide is for the reviewer: the person who reads someone else's PR.

A code review has two goals:

1. **Catch problems early.** A bug found in review costs minutes. The same bug found by users costs hours or days.
2. **Share knowledge.** The reviewer learns the new code, and the author learns from the reviewer. After a good review, two people understand the change instead of one.

A review is not a test of the author. It is two people working together to make the code better.

In this guide, you review PR #12, "feat: add login page", in the sample repo `my-app`. The branch is `feat/login-page`.

## Before you read the code

- **Read the title and description.** Understand what the PR should do and why. If the description is empty or unclear, ask the author to fill it in before you start.
- **Look at the linked issue,** if there is one. It tells you what problem the PR should solve.
- **Look at the checks.** If the build or tests failed, the author should fix them first. There is no need to review code that does not build.
- **Look at the size.** A PR with 50 changed lines takes a few minutes. A PR with 2,000 changed lines is too big to review well. Ask the author to split it.

### See the PR from the terminal

The GitHub CLI shows a lot without opening the browser:

```bash
gh pr view 12          # title, description, status and reviewers
gh pr checks 12        # results of the automatic checks
gh pr diff 12          # the changes, line by line
```

Sample output of `gh pr checks 12`:

```text
All checks were successful
0 cancelled, 0 failing, 2 successful, 0 skipped, and 0 pending checks

   NAME          DESCRIPTION   ELAPSED  URL
✓  build                      1m2s     https://github.com/...
✓  lint                       31s      https://github.com/...
```

### Run the code on your computer

Reading code is good. Running it is better, above all for changes people can see on the screen.

```bash
gh pr checkout 12     # get the PR branch locally
npm install           # install any new packages
npm run dev           # start the app
```

`gh pr checkout 12` creates a local branch with the PR's code and switches to it. When you finish, go back to `main`:

```bash
git switch main
```

Without the GitHub CLI, you can fetch the branch by name:

```bash
git fetch origin
git switch feat/login-page
```

Then test the change like a user would. For a login page, try:

- a correct email and password,
- a wrong password,
- an empty form,
- a very long email.

## Read the changes

1. Open the **Files changed** tab.
2. Read file by file. Tick **Viewed** on a file when you finish it, so GitHub folds it. If the author changes that file later, GitHub unticks it, so you know to look again.
3. To comment on a line, hover over it and click the blue **+**. Drag to select several lines.
4. Click **Start a review** for your first comment. Your comments stay pending until you finish, so the author gets them all at once.

**Add single comment** posts one comment straight away. Use **Start a review** when you have more than one comment.

### A good reading order

- Start with the description and any tests. Tests show what the author expects the code to do.
- Then read the main logic.
- Read config files, lock files and generated files last, or only skim them.

You can also choose **Unified** or **Split** view with the settings icon at the top of the Files changed tab. Split view shows the old code on the left and the new code on the right.

## What to check

- **Does it work?** Does the code do what the description says?
- **Is it correct?** Look for bugs, missing cases and wrong values.
- **Is it safe?** No passwords, keys or `.env` files in the code. User input is checked.
- **Is it clear?** Good names, small functions, no dead code.
- **Is it tested?** Tests or clear manual testing steps.
- **Is it the right size?** If a PR does many things, ask to split it.
- **Docs:** if the change affects how people use the project, the README or docs are updated.

### Questions to ask yourself for each area

**Correctness**

- What happens with empty input, a very large input, or a missing value?
- What happens if the network call fails?
- Are there off-by-one errors in loops or ranges?

**Security**

- Is user input checked before it is used?
- Are error messages safe? For example, a login form should not say "this email does not exist", because that tells an attacker which emails are real.
- Are secrets read from settings, not written in the code?

**Readability**

- Can you understand each function without asking the author?
- Do names say what things are? `isLoggedIn` is clearer than `flag2`.
- Is there code that is commented out or never used?

**Design**

- Is the code in the right place, or does it belong in another file or module?
- Does it repeat code that already exists in the project?

## Suggest a change

You can suggest the exact new code inside a comment. The author can then apply it with one click:

~~~markdown
```suggestion
<h2>Log in</h2>
```
~~~

How to add one:

1. In **Files changed**, click the blue **+** on the line, or drag over several lines.
2. Click the **Add a suggestion** icon in the comment toolbar (it looks like a small page with plus and minus signs). GitHub copies the selected lines into a `suggestion` block.
3. Edit the lines inside the block to show the new code.
4. Add a short reason above the block.

Use suggestions for small, clear fixes: a typo, a better name, a missing check. For bigger changes, describe the idea in words.

## Label your comments

A short word at the start tells the author how important a comment is:

| Label | Meaning |
| --- | --- |
| `blocking:` | must be fixed before merging |
| `suggestion:` | an idea to make it better; the author decides |
| `question:` | you want to understand something |
| `nit:` | a very small thing, like a typo or spacing |
| `praise:` | something done well |

Example: `nit: "Checklist" should start with a capital letter here.`

Without labels, the author must guess. They may spend an hour on a small idea, or ignore a real bug because it sounded like a small idea.

## Good and bad review comments

| Bad comment | Why it is bad | Good comment |
| --- | --- | --- |
| "This is wrong." | It does not say what is wrong or why. | "blocking: If the password is empty, `login()` still calls the API. Can we return early with an error message?" |
| "Why did you do it like this??" | It sounds angry and personal. | "question: I see you call the API from the page component. Was there a reason not to use the `authService` we already have?" |
| "Use better names." | It does not say which names. | "suggestion: `data` could be `loginResponse`, so it is clear what it holds." |
| "LGTM" on a 900-line PR after one minute | It shows the review did not really happen. | "I read the login logic and the tests closely and skimmed the styles. Approving. One nit below." |
| "Rewrite this whole file." | Too big a change for a review comment. | "suggestion: This file is getting long. What do you think about moving the form validation into its own file in a follow-up PR?" |

"LGTM" means "looks good to me". It is fine for a small PR you really read.

## Finish the review

Click **Finish your review** (or **Review changes**) and pick one:

- **Comment:** general feedback, no decision.
- **Approve:** the change is good to merge.
- **Request changes:** the change must be fixed first. If the branch rules need approvals, this blocks the merge until you approve or the review is dismissed.

You cannot approve or request changes on your own PR. You can only comment on it.

Write a short summary in the box before you submit. For example:

```text
Nice work. The login flow works well when I run it locally.
Two blocking points: the empty password case and the error message
for unknown emails. The rest are nits.
```

### Finish the review from the terminal

```bash
gh pr review 12 --comment -b "Looks good, one question in the code."
gh pr review 12 --approve
gh pr review 12 --request-changes -b "Please handle an empty password."
```

Comments on single lines are easier to add on GitHub in the browser.

### Which choice should you pick?

- Pick **Approve** when you would be happy to see the code in `main` today, even if you left a few nits.
- Pick **Request changes** when at least one `blocking:` comment must be fixed first.
- Pick **Comment** when you only have questions, or when you reviewed part of the PR and someone else will give the final decision.

## Review again after changes

When the author pushes fixes and asks for another review:

1. Open the PR. GitHub shows a banner or marks files you already viewed as changed.
2. Click **Files changed**, then use the commits menu to show **changes since your last review**. You then read only the new changes.
3. Check that each of your comments was fixed or answered.
4. Submit a new review: approve, or request changes again with what is still missing.

## Common mistakes

- **Reviewing only the style.** Spacing and names matter, but bugs and security matter more. Let a linter or formatter catch style.
- **Approving without reading.** An approval says "I checked this". Do not give it if you did not.
- **Leaving 40 small comments one by one.** Use **Start a review** so the author gets one notification, not 40.
- **Asking for changes that are outside the PR.** If you see an old problem in another part of the code, open an issue for it instead.
- **Waiting days to review.** The author is blocked while they wait.

## Tips

- **Review in short blocks.** After about an hour, people start to miss things. Take a break.
- **Read the tests first.** They show what the code should do.
- **Say what is good.** One `praise:` comment makes the rest of the review easier to read.
- **Talk when it is faster.** If a thread goes back and forth more than three times, a short call is quicker. Write the result in the thread afterwards.

## Be kind and clear

- Talk about the code, not the person: "This function is long", not "You wrote a long function".
- Explain why, not only what.
- Ask questions when you are not sure: "What happens if the list is empty?"
- Say what is good too.
- Review quickly. A PR that waits for days slows down the whole team.
