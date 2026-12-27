# 6. Protecting branches with rules

Branch rules stop mistakes on important branches like `main`. For example, they can stop anyone from pushing straight to `main`, or stop a merge until the build passes.

GitHub has two ways to do this:

- **Rulesets:** the newer way. One ruleset can cover many branches, and you can turn it on and off.
- **Classic branch protection rules:** the older way. One rule covers the branches that match one name pattern.

Both do similar things. Use rulesets for new repos.

On a free personal account or a free organization, branch rules work in public repos. For private repos you need GitHub Pro (personal account) or GitHub Team (organization).

## Every rule, and what it does

| Rule | What it does |
| --- | --- |
| Restrict creations | Only people on the bypass list can create branches that match. |
| Restrict updates | Only people on the bypass list can push to the branch. |
| Restrict deletions | Nobody can delete the branch. |
| Require linear history | No merge commits. Only squash or rebase merges are allowed. |
| Require deployments to succeed | A deployment, for example to a staging environment, must succeed before merging. |
| Require signed commits | Every commit must have a verified signature. |
| Require a pull request before merging | Nobody can push straight to the branch. All changes go through a PR. |
| Required approvals | How many approving reviews a PR needs before it can be merged. |
| Dismiss stale approvals when new commits are pushed | If the author pushes new commits after an approval, the approval is removed. |
| Require review from Code Owners | The owners in the `CODEOWNERS` file must approve changes to their files. |
| Require approval of the most recent reviewable push | Someone other than the person who pushed last must approve. |
| Require conversation resolution before merging | Every review thread must be resolved before merging. |
| Allowed merge methods | Which of merge, squash and rebase are allowed for this branch. |
| Require status checks to pass | Chosen checks, such as the build or tests, must pass before merging. |
| Require branches to be up to date before merging | The PR branch must include the latest commits from the base branch. |
| Block force pushes | Nobody can rewrite the branch history with `git push --force`. |
| Require merge queue | PRs are merged through a merge queue, which tests them together first ([Guide 18](18-more-topics.md)). |

## Example: a ruleset for a solo repo

| Rule | Setting | Why |
| --- | --- | --- |
| Require a pull request | On | All changes go through a PR. |
| Required approvals | 0 | GitHub does not let you approve your own PR, so with 1 you could never merge when you work alone. |
| Block force pushes | On | Nobody can rewrite the history of `main`. |
| Restrict deletions | On | Nobody can delete `main`. |
| Bypass list | Empty | Even the owner must follow the rules. |

## Set up a ruleset, click by click

1. Open the repo and click **Settings**.
2. In the left menu, click **Rules**, then **Rulesets**.
3. Click **New ruleset**, then **New branch ruleset**.
4. **Ruleset name:** type a clear name, for example `Protect Main`.
5. **Enforcement status:** choose **Active**. (Disabled keeps the ruleset but does not enforce it.)
6. **Bypass list:** leave it empty, so the rules apply to everyone. Add a person, team or app only if they really need to skip the rules.
7. **Target branches:** click **Add target**, then **Include default branch**. To protect more branches, choose **Include by pattern** and type a pattern such as `release/*`.
8. **Branch rules:** tick the rules you want. A good start for a solo repo:
   - Restrict deletions
   - Require a pull request before merging, with Required approvals set to 0
   - Block force pushes
9. If you have a CI workflow ([Guide 13](13-team-setup.md)), tick **Require status checks to pass**, click **Add checks**, and choose the check names, for example `build`.
10. Click **Create**.

Test it: try `git push` straight to `main`. GitHub should reject the push.

The check names only appear in the list after the check has run at least once in the repo recently. Open one PR first so the checks run, then add them to the ruleset.

## Set up a classic branch protection rule, click by click

1. Open the repo and click **Settings**.
2. In the left menu, click **Branches**.
3. Click **Add classic branch protection rule**.
4. **Branch name pattern:** type `main`.
5. Tick the rules you want:
   - **Require a pull request before merging**, and under it **Require approvals** with a number
   - **Dismiss stale pull request approvals when new commits are pushed**
   - **Require review from Code Owners**
   - **Require status checks to pass before merging**, and **Require branches to be up to date before merging**
   - **Require conversation resolution before merging**
   - **Require linear history**
   - **Do not allow bypassing the above settings**, so admins must follow the rules too
6. Leave **Allow force pushes** and **Allow deletions** unticked.
7. Click **Create**.

## Suggested rules by situation

| Setting | Solo repo | Small team | Bigger team |
| --- | --- | --- | --- |
| Require a pull request | On | On | On |
| Required approvals | 0 | 1 | 2 |
| Dismiss stale approvals | Off | On | On |
| Require review from Code Owners | Off | Optional | On |
| Require status checks | On, if you have CI | On | On |
| Require branches to be up to date | Optional | On | On |
| Require conversation resolution | On | On | On |
| Block force pushes | On | On | On |
| Restrict deletions | On | On | On |
| Bypass list | Empty | Empty | Only an emergency admin role |

## What it looks like when a rule works

- `git push` to `main` is rejected with a message about the rules.
- The merge button on a PR is grey, and GitHub lists what is missing, such as "Review required" or "Some checks were not successful".

That means the rules are working. Make a branch and a PR, or fix what is missing.
