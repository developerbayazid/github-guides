# 17. Forks and contributing to other people's repos

When you do not have write access to a repo, for example an open source project, you cannot push a branch to it. Instead you work on a **fork**: your own copy of the repo under your account. You then open a PR from your fork to the original repo.

The original repo is often called **upstream**. Your fork is called **origin**.

## How the pieces fit

There are three copies of the code:

```text
original-owner/project   (upstream, on GitHub)  <- you open the PR here
        |
        | Fork
        v
your-username/project    (origin, on GitHub)    <- you push your branch here
        |
        | git clone
        v
project/                 (on your computer)     <- you write code here
```

- You **pull** new code from **upstream**.
- You **push** your branches to **origin** (your fork).
- You open a **PR** from your fork's branch into upstream's `main`.

You never push to upstream directly. You do not have permission, and that is fine.

## Fork vs branch: which one do I need?

| Situation | Use |
| --- | --- |
| You have write access to the repo (your own repo, or your team's repo) | A branch in the same repo ([Guide 2](02-branches-and-naming.md)) |
| You do not have write access (open source, another team's project) | A fork |

## 1. Read the project's rules first

Look for these files in the repo:

- `README.md`: what the project is and how to run it.
- `CONTRIBUTING.md`: how the project wants you to work (branch names, commit style, tests).
- `CODE_OF_CONDUCT.md`: how to behave in the project.
- Issue labels like `good first issue` or `help wanted`: tasks that are good for new contributors.

For a big change, open an issue first and ask if the maintainers want it. This saves you from work that may not be accepted.

Before you start on an issue, leave a short comment so others know you are working on it:

```text
Hi! I would like to work on this. I plan to add a check for an empty email field. Is that okay?
```

## 2. Fork and clone

On GitHub, click **Fork**, then **Create fork**. Then:

```bash
git clone git@github.com:your-username/project.git
cd project
git remote add upstream git@github.com:original-owner/project.git
git remote -v      # check: origin is your fork, upstream is the original
```

Sample output of `git remote -v`:

```text
origin    git@github.com:your-username/project.git (fetch)
origin    git@github.com:your-username/project.git (push)
upstream  git@github.com:original-owner/project.git (fetch)
upstream  git@github.com:original-owner/project.git (push)
```

With the GitHub CLI, one command does all of this:

```bash
gh repo fork original-owner/project --clone
```

It forks the repo, clones your fork, and adds the `upstream` remote for you.

## 3. Make your change on a branch

```bash
git switch main
git pull upstream main             # get the latest code from the original repo
git switch -c fix/typo-in-readme
# ... edit, commit ...
git push -u origin fix/typo-in-readme   # push to your fork
```

Always make a new branch for each PR. **Do not work on your fork's `main`.** Keep your fork's `main` as a clean copy of upstream's `main`. This makes syncing easy, and lets you open several PRs at the same time.

### If the project asks for a sign-off

Some projects ask you to "sign off" each commit (this is called the DCO, the Developer Certificate of Origin). Add `-s` to your commit:

```bash
git commit -s -m "fix: correct a typo in the README"
```

Git adds a line like this at the end of the message:

```text
Signed-off-by: Your Name <you@example.com>
```

Some projects instead ask you to sign a CLA (Contributor License Agreement). A bot usually comments on your PR with a link. Read it carefully before you agree.

## 4. Open the PR

On your fork's page, click **Compare & pull request**. Check that:

- **base repository** is the original repo, and **base** is its `main`.
- **head repository** is your fork, and **compare** is your branch.

Keep **Allow edits by maintainers** ticked. Then the maintainers can push small fixes to your branch.

If the project uses GitHub Actions, a maintainer may need to approve the checks before they run on a PR from a first-time contributor. Your PR may show the checks as waiting until then. This is normal.

From the terminal, run this inside your clone:

```bash
gh pr create --repo original-owner/project --base main --fill
```

### A good open source PR description

Bad:

```text
fixed stuff
```

Good:

```text
Fix a typo in the install steps

The README said `npm instal`. It now says `npm install`.

Closes #42
```

The good one says what changed, why, and which issue it closes. Maintainers can review it in seconds.

## 5. Keep your fork up to date

The original repo keeps moving while you work. Sync often.

On your fork's page, click **Sync fork**, then **Update branch**. Or from the terminal:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

With the GitHub CLI: `gh repo sync your-username/project`.

To update your PR branch after that, follow [Guide 10](10-keeping-your-branch-up-to-date.md), using `upstream/main` in place of `origin/main`. For example:

```bash
git switch fix/typo-in-readme
git fetch upstream
git rebase upstream/main
git push --force-with-lease
```

Many projects prefer a rebase here, so the PR has no merge commits. Check `CONTRIBUTING.md`.

## 6. After your PR is merged

```bash
git switch main
git fetch upstream
git merge upstream/main       # your change is now in upstream's main
git push origin main          # update your fork
git branch -d fix/typo-in-readme
git push origin --delete fix/typo-in-readme   # delete the branch on your fork
```

If the maintainers used squash merge, use `git branch -D` instead of `-d` ([Guide 12](12-after-the-merge.md)).

## 7. Be a good contributor

- Keep each PR small and about one thing.
- Follow the project's style, even if you prefer another.
- Run the project's tests before you open the PR.
- Be patient. Maintainers are often volunteers. Wait about a week before you send a polite reminder.
- Answer review comments politely ([Guide 9](09-handling-review-feedback.md)).
- If you can no longer finish a PR, say so in a comment, so someone else can take it over.

## Common mistakes

| Mistake | What goes wrong | Better way |
| --- | --- | --- |
| Working on your fork's `main` | Your `main` no longer matches upstream, and every new PR includes old commits. | Always make a new branch. |
| Never syncing the fork | Your branch starts from old code, and you get conflicts. | Sync before every new branch. |
| Trying to push to upstream | You get a permission error. | Push to `origin` (your fork) and open a PR. |
| A huge PR with many changes | Maintainers cannot review it, and it waits for weeks. | One small PR for each change. |
| Starting big work without asking | The maintainers may not want the change. | Open an issue first and ask. |
| Unticking **Allow edits by maintainers** | Maintainers cannot fix small things for you, so the PR is slower. | Leave it ticked. |

## Quick checklist

- [ ] Read `README.md` and `CONTRIBUTING.md`
- [ ] Fork the repo and add `upstream`
- [ ] Sync your fork's `main`
- [ ] Make a new branch for the change
- [ ] Follow the project's commit style (sign off if asked)
- [ ] Push to your fork and open the PR to upstream's `main`
- [ ] Keep **Allow edits by maintainers** ticked
- [ ] Answer reviews and keep the branch up to date
