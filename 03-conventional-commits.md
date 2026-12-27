# 3. Conventional Commits

Conventional Commits is a simple format for commit messages:

```text
<type>: <short description in lowercase, no full stop>
```

## Common types

| Type | Use it for |
| --- | --- |
| `feat` | a new feature |
| `fix` | a bug fix |
| `docs` | documentation only |
| `style` | formatting, no logic change |
| `refactor` | a code change that is not a fix or a feature |
| `test` | adding or fixing tests |
| `chore` | setup, tools, config |
| `ci` | changes to CI files, such as GitHub Actions |
| `perf` | a change that makes the code faster |

## Example: the commits on PR #12

```text
feat: add login page
fix: show an error for a wrong password
```

## Optional scope

You can add the part of the project in brackets:

```text
feat(auth): add login page
fix(auth): show an error for a wrong password
```

## Breaking changes

If a change breaks something that used to work, add `!` after the type, or write `BREAKING CHANGE:` in the body:

```text
feat!: change the config file format
```

## Body and footer

Put longer details in the body, after an empty line. Link an issue in the footer:

```text
fix: show an error for a wrong password

The form showed no message when the password was wrong.

Closes #12
```

## Tips

- Write in the imperative mood: "add", not "added" or "adds". Read it as "This commit will add ...".
- Keep the first line under about 72 characters.
- Make one commit for one idea. Small commits are easy to review and easy to undo.
