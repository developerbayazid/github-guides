# 8. AI code review

AI tools read the diff and post comments like a human reviewer. They are fast and catch many small problems, but they can be wrong. You are still the owner of the code.

## CodeRabbit

CodeRabbit is a GitHub App that reviews pull requests.

- Install it only on the repos that need it. That is the safe choice: give an app access to the fewest repos it needs.
- Depending on its settings, it reviews new PRs by itself. You can also start a review by commenting `@coderabbitai review` on the PR.
- It posts a summary, comments on lines marked by importance (for example "Minor"), and sometimes a "Prompt to fix" that you can give to an AI coding tool.
- Free plans and trials have limits. If you see a message like "Review limit reached", you have used your review allowance for now and must wait. It is not a problem with your code.

Other AI review apps work in a similar way. Check each app's own docs for its commands.

## GitHub Copilot code review

Copilot can review a PR if your Copilot plan includes code review. Then you can add **Copilot** as a reviewer in the **Reviewers** box. Without that plan, the option does not appear or does not work.

## Authorizing an app vs installing an app

These two screens look similar but do different things:

- **Authorizing (OAuth):** you let the tool know who you are and act as you. This is like "Sign in with GitHub" on the tool's website.
- **Installing a GitHub App:** you give the app access to chosen repositories. It then works as its own bot account, for example `coderabbitai[bot]`.

Many AI review apps ask for both: authorizing, so you can log in to their dashboard, and installing, so their bot can read and comment on your repo.

## Using AI review well

- Read every AI comment and decide if it is right, partly right or wrong.
- Reply to each one with what you did, then resolve it ([Guide 9](09-handling-review-feedback.md)).
- Do not merge only because the AI found nothing. A person should still read important changes.
- Never paste passwords or keys into an AI prompt.
