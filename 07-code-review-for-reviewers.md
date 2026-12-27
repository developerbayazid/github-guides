# 7. Code review: how to review a PR

This guide is for the reviewer: the person who reads someone else's PR.

## Before you read the code

- Read the title and description. Understand what the PR should do and why.
- Look at the checks. If the build failed, the author should fix it first.
- If you want to run it, check it out on your computer:

```bash
gh pr checkout 12     # get the PR branch locally
npm install
npm run dev
```

## Read the changes

1. Open the **Files changed** tab.
2. Read file by file. Tick **Viewed** on a file when you finish it, so GitHub folds it.
3. To comment on a line, hover over it and click the blue **+**. Drag to select several lines.
4. Click **Start a review** for your first comment. Your comments stay pending until you finish, so the author gets them all at once.

**Add single comment** posts one comment straight away. Use **Start a review** when you have more than one comment.

## What to check

- **Does it work?** Does the code do what the description says?
- **Is it correct?** Look for bugs, missing cases and wrong values.
- **Is it safe?** No passwords, keys or `.env` files in the code. User input is checked.
- **Is it clear?** Good names, small functions, no dead code.
- **Is it tested?** Tests or clear manual testing steps.
- **Is it the right size?** If a PR does many things, ask to split it.
- **Docs:** if the change affects how people use the project, the README or docs are updated.

## Suggest a change

You can suggest the exact new code inside a comment. The author can then apply it with one click:

~~~markdown
```suggestion
<h2>Log in</h2>
```
~~~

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

## Finish the review

Click **Finish your review** (or **Review changes**) and pick one:

- **Comment:** general feedback, no decision.
- **Approve:** the change is good to merge.
- **Request changes:** the change must be fixed first. If the branch rules need approvals, this blocks the merge until you approve or the review is dismissed.

You cannot approve or request changes on your own PR. You can only comment on it.

## Be kind and clear

- Talk about the code, not the person: "This function is long", not "You wrote a long function".
- Explain why, not only what.
- Ask questions when you are not sure: "What happens if the list is empty?"
- Say what is good too.
- Review quickly. A PR that waits for days slows down the whole team.
