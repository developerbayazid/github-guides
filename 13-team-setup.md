# 13. Setting up a repo for a team

When you work alone, a protected `main` and PRs are enough. A team needs more: clear roles, required reviews, automatic checks and shared templates. This guide shows each part and how to set it up.

## 1. Create an organization

An organization is a shared account for a team. The repos belong to the organization, not to one person, so nothing breaks when someone leaves.

1. Click your profile picture, then **Your organizations**.
2. Click **New organization** and choose a plan. The free plan is fine to start.
3. Invite people by their GitHub username or email.

To move an existing repo into it: **Settings > General > Danger Zone > Transfer ownership**.

On the free organization plan, branch rules work in public repos only. For branch rules in private repos you need GitHub Team.

## 2. Create teams

A team is a group of people inside the organization, for example `backend`, `frontend` or `devops`. You give access to a whole team at once, and you can tag a team in a PR, like `@my-org/backend`.

1. Open the organization and click **Teams**.
2. Click **New team**, type a name, and add members.

## 3. Give the right role to each team

Each person or team gets one role on a repo:

| Role | What they can do | Good for |
| --- | --- | --- |
| Read | View and clone the code, open issues, comment | People who only need to see the code |
| Triage | Read, plus manage issues and PRs (labels, assignees, close) | Project managers, support |
| Write | Triage, plus push branches and merge PRs | Developers |
| Maintain | Write, plus manage some repo settings | Team leads |
| Admin | Everything, including settings, rules and deleting the repo | One or two owners only |

To set them: open the repo, then **Settings > Collaborators and teams > Add teams**, choose the team and the role.

Give each person the lowest role they need. Most developers need **Write**, not Admin.

Also set a safe default for the whole organization: **Organization settings > Member privileges > Base permissions**. **Read** or **No permission** is safer than Write.

## 4. Choose a branch strategy

**GitHub flow** (best for most teams, and for projects that deploy often):

- `main` is always ready to deploy.
- Every change is a short branch from `main`, then a PR back into `main`.

**Git flow** (for projects with planned releases):

- `main` holds released code only.
- `develop` collects finished features.
- `feature/*` branches start from `develop` and go back into it.
- `release/*` branches prepare a release, then go into `main` and `develop`.
- `hotfix/*` branches fix urgent bugs in `main`.

Start with GitHub flow. Move to Git flow only if you really need release branches.

If you use `develop`, you can make it the default branch, so new PRs target it: **Settings > General > Default branch**.

## 5. Add a CODEOWNERS file

`CODEOWNERS` says who owns which files. GitHub asks those people or teams to review any PR that touches their files.

Create `.github/CODEOWNERS`:

```text
# Default owners for everything
*                   @my-org/leads

# Frontend code
/app/               @my-org/frontend
/components/        @my-org/frontend

# Backend code
/api/               @my-org/backend

# Infrastructure and workflows
/.github/workflows/ @my-org/devops
/infra/             @my-org/devops
```

The last matching line wins. Teams must have at least Write access to the repo to be code owners.

## 6. Add a CI workflow

CI (continuous integration) runs checks on every PR, so broken code cannot be merged. With GitHub Actions, create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run build
```

The job name, `build`, is the check name you choose later in the branch rules.

## 7. Protect the branches

Follow [Guide 6](06-protecting-branches.md) and turn on these rules for `main` (and `develop` if you use it):

- Require a pull request before merging, with 1 or 2 required approvals
- Dismiss stale approvals when new commits are pushed
- Require review from Code Owners
- Require approval of the most recent reviewable push
- Require conversation resolution before merging
- Require status checks to pass: add `build`
- Require branches to be up to date before merging
- Block force pushes
- Restrict deletions
- Bypass list: empty, or only one emergency admin team

## 8. Set the merge options

Open **Settings > General > Pull Requests**:

- Allow only the merge methods your team agrees on. Many teams allow only **Squash merging**, so `main` has one commit per PR.
- For squash merging, choose **Default to pull request title** for the commit message. Then the PR title, in Conventional Commits format, becomes the commit on `main`.
- Tick **Always suggest updating pull request branches**.
- Tick **Allow auto-merge**.
- Tick **Automatically delete head branches**.

## 9. Add templates

**PR template:** `.github/pull_request_template.md` ([Guide 5](05-pr-templates.md)).

**Issue templates:** put files in `.github/ISSUE_TEMPLATE/`. For example, `.github/ISSUE_TEMPLATE/bug_report.md`:

```markdown
---
name: Bug report
about: Report something that does not work
labels: bug
---

## What happened

## What you expected

## Steps to reproduce

1.
2.

## Screenshots
```

Make a second file, `feature_request.md`, in the same way.

## 10. Labels and a project board

- **Labels:** in **Issues > Labels**, create labels such as `bug`, `feature`, `docs`, `needs-review` and `blocked`.
- **Project board:** in the organization, click **Projects > New project** and choose the **Board** view. Columns like Todo, In progress, In review and Done show who is working on what.

## 11. Environments and secrets

- **Secrets:** passwords and keys for workflows go in **Settings > Secrets and variables > Actions**, never in the code.
- **Environments:** in **Settings > Environments**, create `staging` and `production`. You can limit which branches can deploy to each one and give each its own secrets.
- **Required reviewers:** an environment can need a person's approval before a deploy runs.

Environments work in public repos on all plans. In private repos, environments need GitHub Pro or Team, and required reviewers for environments need GitHub Enterprise.

## 12. Security settings

Open **Settings > Code security** (or **Security**) and turn on what your plan offers:

- **Dependabot alerts:** warn you about packages with known security problems.
- **Dependabot security updates:** open PRs to update those packages.
- **Secret scanning and push protection:** warn you, or block the push, when someone commits a key or password.

## 13. AI review for the team

- Install the AI review app (for example CodeRabbit) on the organization, and give it access only to the repos that need it ([Guide 8](08-ai-code-review.md)).
- Agree as a team that AI review helps a human review and does not replace it.

## 14. Write the team rules down

Add a `CONTRIBUTING.md` file in the repo root. Keep it short:

- How to name branches ([Guide 2](02-branches-and-naming.md))
- How to write commits and PR titles ([Guide 3](03-conventional-commits.md))
- How big a PR should be
- Who reviews, and how fast reviews should happen
- Which merge method to use

GitHub shows a link to this file when people open a PR or an issue.

## Team setup checklist

1. Create an organization and invite people.
2. Create teams.
3. Give each team the lowest role it needs.
4. Choose GitHub flow or Git flow.
5. Add `.github/CODEOWNERS`.
6. Add a CI workflow.
7. Protect `main` (and `develop`) with a ruleset.
8. Set the merge options.
9. Add PR and issue templates.
10. Create labels and a project board.
11. Add secrets and environments.
12. Turn on the security settings.
13. Set up AI review.
14. Write `CONTRIBUTING.md`.
