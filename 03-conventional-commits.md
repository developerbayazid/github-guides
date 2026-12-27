# 3. Conventional Commits

Conventional Commits is a simple format for commit messages:

```text
<type>: <short description in lowercase, no full stop>
```

The full format has an optional scope, body and footer:

```text
<type>(<scope>): <short description>

<body: why you made the change, in full sentences>

<footer: links to issues, breaking changes>
```

## Why use a format at all

Compare these two histories of the same project:

```text
Bad history                       Good history
-----------                       ------------
update                            feat: add login page
fix                               fix: show an error for a wrong password
wip                               docs: add login steps to the README
changes                           refactor: move form checks into a helper
final fix 2                       chore: update eslint to the latest version
```

With the good history you can:

- See at a glance what each commit does.
- Find all bug fixes with one search: `git log --oneline --grep="^fix"`.
- Generate release notes and version numbers with tools.
- Review a PR faster, because each commit explains itself.

## Common types

| Type | Use it for | Example |
| --- | --- | --- |
| `feat` | a new feature | `feat: add login page` |
| `fix` | a bug fix | `fix: show an error for a wrong password` |
| `docs` | documentation only | `docs: explain how to run the app locally` |
| `style` | formatting, no logic change | `style: format login form with prettier` |
| `refactor` | a code change that is not a fix or a feature | `refactor: move form checks into a helper` |
| `test` | adding or fixing tests | `test: add tests for the login form` |
| `chore` | setup, tools, config | `chore: update eslint to the latest version` |
| `ci` | changes to CI files, such as GitHub Actions | `ci: run tests on every pull request` |
| `perf` | a change that makes the code faster | `perf: load the login page images lazily` |
| `build` | the build system or dependencies | `build: upgrade next to version 15` |
| `revert` | undoing an earlier commit | `revert: add login page` |

`style` means code formatting (spaces, semicolons). It does not mean CSS. A change to the look of a page is usually `feat` or `fix`.

### How to choose a type

Ask yourself these questions in order:

1. Does the user get something new? Use `feat`.
2. Does it fix something that was broken? Use `fix`.
3. Is it only text in docs or comments? Use `docs`.
4. Is it only tests? Use `test`.
5. Does the code work the same, but look or read better? Use `refactor` or `style`.
6. Is it tools, config or dependencies? Use `chore`, `build` or `ci`.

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
docs(readme): add login steps
ci(github): cache npm packages
```

Use the same few scopes every time. Your team can agree on a list, such as `auth`, `api`, `ui` and `db`.

## Breaking changes

If a change breaks something that used to work, add `!` after the type (and scope), or write `BREAKING CHANGE:` in the footer:

```text
feat!: change the config file format
```

```text
feat(api)!: remove the old /v1/login endpoint
```

```text
feat(api): return user data as an object

BREAKING CHANGE: /login now returns { user: {...} } instead of a plain list.
Update every client that reads this response.
```

A breaking change means other code or other people must change something after this commit. Use it carefully.

## Body and footer

Put longer details in the body, after an empty line. Link an issue in the footer:

```text
fix: show an error for a wrong password

The form showed no message when the password was wrong.
Users thought the page was frozen.

Closes #8
```

The body explains **why**. The code already shows **what** changed.

To write a body, run `git commit` without `-m`. Git opens your editor. Write the first line, an empty line, and then the body. Save and close the editor.

You can also give several `-m` options. Each one becomes a new paragraph:

```bash
git commit -m "fix: show an error for a wrong password" -m "The form showed no message when the password was wrong."
```

## Good and bad commit messages

| Bad | Why | Good |
| --- | --- | --- |
| `fixed stuff` | No type, says nothing. | `fix: show an error for a wrong password` |
| `feat: Added login page.` | Past tense, capital letter, full stop. | `feat: add login page` |
| `feat: add login page and fix navbar and update readme` | Three changes in one commit. | Three commits, one for each change. |
| `fix: bug` | Which bug? | `fix: stop the login button from sending twice` |
| `feature: add login page` | `feature` is not a standard type. | `feat: add login page` |
| `feat:add login page` | Missing space after the colon. | `feat: add login page` |

## How this fits pull requests

When a team uses **squash and merge**, all commits on the branch become one commit on `main`. GitHub can use the PR title as that commit message. So write the PR title in the same format:

```text
PR title:            feat: add login page
Commit on main:      feat: add login page (#12)
```

GitHub adds `(#12)`, the PR number, at the end. This links the commit back to the PR. See [Guide 11](11-merging.md) for the merge options.

If you squash and merge, the commits inside the branch matter less. But they still help the reviewer, so keep them clear.

## Fix a commit message

Fix the last commit message before you push:

```bash
git commit --amend -m "feat: add login page"
```

If you already pushed it to your own feature branch, you can amend and then push with `git push --force-with-lease`. Never rewrite commits that are already on `main`. For older commits, see the "tidy your commits" part of [Guide 18](18-more-topics.md).

## Optional: check messages automatically

Tools can check every commit message for you:

- **commitlint** checks that a message follows the Conventional Commits rules. You can run it before each commit with a Git hook (for example with the tool Husky) or in a CI job on every PR.
- **Release tools** such as semantic-release or release-please read the commit types to choose the next version number and write a changelog.

A small example setup for commitlint in a Node.js project:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
echo "export default { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
echo "feat: add login page" | npx commitlint      # passes
echo "added login" | npx commitlint               # fails, with an error message
```

These tools are optional. The format works fine without them.

## Tips

- Write in the imperative mood: "add", not "added" or "adds". Read it as "This commit will add ...".
- Keep the first line under about 72 characters.
- Make one commit for one idea. Small commits are easy to review and easy to undo.
- Commit often while you work. You can tidy the commits before review ([Guide 18](18-more-topics.md)).
- If you cannot describe a commit in one short line, it probably does too much. Split it.
