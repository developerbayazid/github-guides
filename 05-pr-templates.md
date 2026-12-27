# 5. PR templates

A PR template fills the description box with headings every time someone opens a PR.

## Where it lives

Put it at `.github/pull_request_template.md`. GitHub also accepts the file in the repo root or in a `docs/` folder.

## Why it had to be on main first

GitHub reads the template from the default branch. If the template is only on your feature branch, GitHub does not see it when you open the PR.

So add the template in its own PR and merge it into `main` first. Open your other PRs after that.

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

## Tips for filling it in

- Fill in every section. Write "None" if a section does not apply, so the reviewer knows you did not forget it.
- Tick a checkbox only when it is really true.
- Update the description when the PR changes. For example, tick "AI review feedback addressed" after you fix and resolve the AI comments, before you merge.
