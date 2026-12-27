# 8. AI code review

AI tools read the diff and post comments like a human reviewer. They are fast and catch many small problems, but they can be wrong. You are still the owner of the code.

This guide explains what AI review is good at, how to set it up safely, and how to work with its comments. The example is PR #12, "feat: add login page", in the sample repo `my-app`.

## What AI review is good at, and what it is not

AI review is good at:

- spotting common bugs, like a missing `null` check or an unused variable,
- finding typos and unclear names,
- noticing simple security problems, like a secret written in the code,
- writing a short summary of a large PR,
- giving fast feedback, often a few minutes after you push.

AI review is not good at:

- knowing your product and your users,
- knowing what your team agreed in a meeting,
- judging if a feature is a good idea at all,
- understanding code it cannot see, like another repo or a private service.

So use AI review as a first pass, before a person reviews. It does not replace a person.

## CodeRabbit

CodeRabbit is a GitHub App that reviews pull requests.

- Install it only on the repos that need it. That is the safe choice: give an app access to the fewest repos it needs.
- Depending on its settings, it reviews new PRs by itself. You can also start a review by commenting `@coderabbitai review` on the PR.
- It posts a summary, comments on lines marked by importance (for example "Minor"), and sometimes a "Prompt to fix" that you can give to an AI coding tool.
- Free plans and trials have limits. If you see a message like "Review limit reached", you have used your review allowance for now and must wait. It is not a problem with your code.

Other AI review apps work in a similar way. Check each app's own docs for its commands, its settings file and its limits, because these change over time.

### Ask for a review from the terminal

Any comment command can be posted with the GitHub CLI:

```bash
gh pr comment 12 -b "@coderabbitai review"
```

## GitHub Copilot code review

Copilot can review a PR if your Copilot plan includes code review. Then you can add **Copilot** as a reviewer in the **Reviewers** box. Without that plan, the option does not appear or does not work.

Copilot posts its review like a normal reviewer, with comments on lines. Check GitHub's own docs for which plans include it and for any settings your organization must turn on.

## Authorizing an app vs installing an app

These two screens look similar but do different things:

- **Authorizing (OAuth):** you let the tool know who you are and act as you. This is like "Sign in with GitHub" on the tool's website.
- **Installing a GitHub App:** you give the app access to chosen repositories. It then works as its own bot account, for example `coderabbitai[bot]`.

Many AI review apps ask for both: authorizing, so you can log in to their dashboard, and installing, so their bot can read and comment on your repo.

## Install an AI review app safely, step by step

1. Open the app's page on the GitHub Marketplace or on the app's own website.
2. Click **Install** (or **Configure**).
3. Choose the account or organization that owns the repo.
4. Under **Repository access**, choose **Only select repositories**, and pick only `my-app`. Avoid **All repositories** unless you really need it.
5. Read the list of permissions the app asks for. A review app needs to read code and write comments on pull requests. Be careful if it asks for much more.
6. Click **Install**.

To check or change it later, open **Settings > Integrations > Applications** for a personal account (or **Organization settings > GitHub Apps** for an organization), find the app, and click **Configure**. You can add or remove repos, or uninstall the app there.

## Read an AI comment: a worked example

Imagine the AI posts this comment on `app/login/page.tsx`:

```text
Potential issue (Major)
The password is logged to the console on line 24:
    console.log("login attempt", email, password);
Logging passwords can expose user secrets in browser tools or logs.
Remove the password from the log.
```

This comment is right. You fix it, push, reply and resolve:

```bash
git add app/login/page.tsx
git commit -m "fix: stop logging the password on login"
git push
```

Reply: `Good catch. Removed the password from the log in the latest commit.`

Now imagine a second comment:

```text
Suggestion (Minor)
Consider using a form library for validation instead of manual checks.
```

This may be a fine idea, but it is too big for this PR, and your team may not want a new library. You do not have to do it. Reply and resolve:

`Thanks. We keep validation simple for now. I opened issue #15 to look at form libraries later.`

## Good and bad ways to answer AI comments

| Bad | Why it is bad | Good |
| --- | --- | --- |
| Resolve every AI comment without reading | You may hide a real bug. | Read each one, then fix it or explain why not. |
| Apply every AI suggestion without thinking | The AI can be wrong, or the change can break other code. | Apply it only after you understand it and test it. |
| Argue with the bot in long replies | The bot will not remember the discussion. | Write one short reply for people who read the PR later. |
| Merge because "the AI found nothing" | AI misses problems in logic and product rules. | Ask a person to review important changes too. |

## Using AI review well

- Read every AI comment and decide if it is right, partly right or wrong.
- Reply to each one with what you did, then resolve it ([Guide 9](09-handling-review-feedback.md)).
- Do not merge only because the AI found nothing. A person should still read important changes.
- Never paste passwords or keys into an AI prompt.

## Common mistakes

- **Giving the app access to all repos.** Choose only the repos that need it.
- **Thinking a "limit reached" message means your code is broken.** It only means the app's review allowance is used up for now.
- **Copying a "Prompt to fix" into another AI tool without reading it.** Read what it will change first, and test the result.
- **Letting the AI decide design questions.** The team decides. The AI only gives ideas.

## Tips

- Let the AI review first, fix the easy findings, then ask a person to review. The person's time then goes to the hard questions.
- If an app reviews every push and creates noise, check its settings. Many apps let you turn off automatic reviews or skip draft PRs.
- Keep PRs small. AI review, like human review, works better on small changes.
