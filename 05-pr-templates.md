# 5. PR templates

A PR template fills the description box with headings every time someone opens a PR.

## Why use a template

Without a template, every author writes the description in a different way, and people forget important parts, such as how they tested the change. A template:

- Reminds the author what to write.
- Gives every PR the same shape, so reviewers know where to look.
- Adds a checklist of things to do before merging.

## Where it lives

Put it at `.github/pull_request_template.md`. GitHub also accepts the file in the repo root or in a `docs/` folder.

The file name is not case-sensitive, so `PULL_REQUEST_TEMPLATE.md` works too. Use one location only, so nobody is confused about which file is used.

## Why it has to be on main first

GitHub reads the template from the default branch. If the template is only on your feature branch, GitHub does not see it when you open the PR.

So add the template in its own PR and merge it into `main` first. Open your other PRs after that.

## Step by step: add a template

```bash
git switch main
git pull
git switch -c chore/add-pr-template
mkdir -p .github
# create .github/pull_request_template.md in your editor, then:
git add .github/pull_request_template.md
git commit -m "chore: add pull request template"
git push -u origin chore/add-pr-template
gh pr create --base main --fill
```

Merge this PR. From now on, every new PR starts with the template.

The template only fills the box when a PR is created. Old PRs do not change.

## An example template

A simple template with four sections:

```markdown
## Summary of changes

## Reason for the changes

## Testing or verification

## Review checklist

- [ ] I tested the change locally
- [ ] The build passes
- [ ] AI review feedback addressed
- [ ] I updated the docs if needed
```

## A fuller template with hints

You can add short hints inside HTML comments. They are visible while the author writes, but they do not show on the PR page:

```markdown
## Summary of changes
<!-- What did you change? Use short bullet points. -->

## Reason for the changes
<!-- Why is this needed? Link the issue, for example: Closes #8 -->

## Type of change
- [ ] New feature (feat)
- [ ] Bug fix (fix)
- [ ] Docs only (docs)
- [ ] Refactor or tooling (refactor, chore)
- [ ] Breaking change

## Testing or verification
<!-- How did you check that it works? List the steps. -->

## Screenshots
<!-- For any change people can see. Delete this section if not needed. -->

## Review checklist
- [ ] I read my own diff
- [ ] I tested the change locally
- [ ] Tests and the build pass
- [ ] I updated the docs if needed
- [ ] There are no passwords, keys or `.env` files in the change
- [ ] AI review feedback addressed
```

## The template filled in for PR #12

```markdown
## Summary of changes
- Adds a login page at `/login`.
- Adds a "Log in" link to the navbar.

## Reason for the changes
Users had no way to log in. Closes #8

## Type of change
- [x] New feature (feat)
- [ ] Bug fix (fix)
- [ ] Docs only (docs)
- [ ] Refactor or tooling (refactor, chore)
- [ ] Breaking change

## Testing or verification
- Logged in with a test user on `npm run dev`.
- Wrong password shows an error message.

## Screenshots
(login page screenshot)

## Review checklist
- [x] I read my own diff
- [x] I tested the change locally
- [x] Tests and the build pass
- [ ] I updated the docs if needed
- [x] There are no passwords, keys or `.env` files in the change
- [ ] AI review feedback addressed
```

The last box stays empty until the AI review comments are handled. Tick it then.

## More than one template

A repo can have different templates for different kinds of PRs. Put them in a folder:

```text
.github/
  PULL_REQUEST_TEMPLATE/
    feature.md
    bug_fix.md
```

An example `bug_fix.md`:

```markdown
## What was broken
<!-- Describe the bug. Link the issue: Fixes #23 -->

## Cause
<!-- Why did it happen? -->

## Fix
<!-- What did you change? -->

## How to test
1.
2.

## Checklist
- [ ] I added a test that fails without this fix
- [ ] I tested the change locally
```

With a folder of templates, GitHub does not fill the description box by itself. To use one, add `template=` and the file name to the "compare" link:

```text
https://github.com/your-username/my-app/compare/main...feat/login-page?template=feature.md
```

Many teams keep one default template at `.github/pull_request_template.md` for everyday use, and add these links in the default template or in their docs for the special cases.

From the terminal, `gh pr create --template feature.md` starts the description from that template.

## Templates for issues

Issues can have templates too, in `.github/ISSUE_TEMPLATE/`. [Guide 13](13-team-setup.md) shows an example.

## Good and bad templates

| Bad | Why | Better |
| --- | --- | --- |
| 20 headings and 15 checkboxes | Nobody fills it in properly. | 4 to 6 sections that really matter. |
| Checkboxes nobody can check, like "Code is perfect" | They are always ticked without thinking. | Concrete checks, like "I tested the change locally". |
| No hints | Authors do not know what to write. | Short hints in `<!-- -->` comments. |

## Tips for filling it in

- Fill in every section. Write "None" if a section does not apply, so the reviewer knows you did not forget it.
- Tick a checkbox only when it is really true.
- Update the description when the PR changes. For example, tick "AI review feedback addressed" after you fix and resolve the AI comments, before you merge.
- Do not delete the template headings to save time. Reviewers look for them.

## Common mistakes

- **The template does not show up.** It is not on the default branch yet, or the file is in the wrong place or has the wrong name. Check `.github/pull_request_template.md` on `main`.
- **The PR was opened from the terminal and the template is missing.** `gh pr create --fill` uses your commit messages instead of the template. Run `gh pr create` without `--fill`, or `gh pr edit 12 --body-file` with a filled-in copy.
- **Old PRs did not change.** That is normal. The template only applies to new PRs.
