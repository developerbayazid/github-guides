# GitHub cheat sheet

## Setup and SSH keys

Set your name and email once per machine; every commit carries them.

```bash
git config --global user.name "Your Name"        # name on every commit
git config --global user.email "you@example.com" # use the email on your GitHub account
git config --global init.defaultBranch main      # new repos start on main
git config --global pull.rebase false            # git pull merges (set true to rebase)
git config --global core.editor "code --wait"    # VS Code for commit messages
git config --list                                # show all settings
```

An SSH key lets you push without typing a password.

```bash
ssh-keygen -t ed25519 -C "you@example.com"  # create a key in ~/.ssh/id_ed25519
eval "$(ssh-agent -s)"                     # start the SSH agent
ssh-add ~/.ssh/id_ed25519                  # load the key into the agent
cat ~/.ssh/id_ed25519.pub                  # copy this into GitHub > Settings > SSH and GPG keys
ssh -T git@github.com                      # test: should greet you by username
```

Useful aliases save typing:

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.lg "log --oneline --graph --decorate --all"
```

## Start a repo

Clone an existing repo, or turn a folder into a new one.

```bash
git clone git@github.com:user/repo.git          # copy a repo over SSH
git clone git@github.com:user/repo.git my-app   # clone into a folder named my-app
git clone --depth 1 <url>                       # only the latest commit (fast, small)

git init                                        # make the current folder a repo
git remote add origin git@github.com:user/repo.git  # link it to GitHub
git branch -M main                              # name the branch main
git push -u origin main                         # first push, sets upstream
```

## Daily basics

The everyday loop is: check status, stage, commit, push.

```bash
git status                       # what changed, what is staged
git status -s                    # short version
git add file.php                 # stage one file
git add .                        # stage everything in this folder
git add -p                       # stage piece by piece (review each change)
git commit -m "Add order API"    # commit staged changes
git commit -am "Fix typo"        # stage tracked files and commit in one step
git commit --amend               # fix the last commit's message or add forgotten files
git rm old.php                   # delete a file and stage the delete
git mv a.php b.php               # rename a file and stage it
```

Good commit messages start with a verb and say what changed: `Add WhatsApp order sync`, `Fix cart total rounding`.

## Branches, merge and rebase

Do each feature or fix on its own branch, then bring it back into main.

```bash
git branch                        # list local branches
git branch -a                     # include remote branches
git switch -c feature/cart        # create a branch and move to it
git checkout -b feature/cart      # older way: create a branch and move to it
git switch main                   # move to an existing branch
git checkout main                 # older way to switch branches
git branch -m old-name new-name   # rename a branch
git branch -d feature/cart        # delete a merged branch
git branch -D feature/cart        # force delete an unmerged branch
git push origin --delete feature/cart  # delete the branch on GitHub
```

Merge keeps history as it happened and adds a merge commit. Rebase replays your commits on top of main for a straight line.

```bash
git switch main
git merge feature/cart            # merge the branch into main
git merge --no-ff feature/cart    # always create a merge commit

git switch feature/cart
git rebase main                   # replay your branch on the latest main
git rebase -i HEAD~3              # squash, reorder or reword the last 3 commits
git rebase --continue             # after fixing a conflict
git rebase --abort                # give up and go back
```

Rebase only branches that you alone work on. Never rebase a shared branch like main after others have pulled it.

| Use | When |
| --- | --- |
| Merge | Shared branches, keeping the full record |
| Rebase | Tidying your own branch before a pull request |
| Squash merge | One clean commit per pull request on main |

## Remotes: push, pull, fetch

Fetch downloads changes without touching your files; pull fetches and then merges.

```bash
git remote -v                         # list remotes and their URLs
git remote add upstream <url>         # add the original repo of a fork
git remote set-url origin <new-url>   # change a remote's URL (HTTPS to SSH, say)

git fetch                             # download new commits, change nothing locally
git fetch --prune                     # also drop branches deleted on GitHub
git pull                              # fetch + merge into your branch
git pull --rebase                     # fetch + rebase your commits on top

git push                              # send commits to the upstream branch
git push -u origin feature/cart       # first push of a new branch
git push --force-with-lease           # safe force push after a rebase
git push --tags                       # send tags too
```

Use `--force-with-lease`, not `--force`: it refuses to overwrite commits someone else pushed.

## Stash

Stash parks unfinished work so you can switch branches with a clean tree.

```bash
git stash                         # park tracked changes
git stash -u                      # include untracked files
git stash push -m "half cart UI"  # park with a name
git stash list                    # see parked work
git stash pop                     # bring back the latest and remove it from the list
git stash apply stash@{1}         # bring back one, keep it in the list
git stash drop stash@{1}          # delete one
git stash clear                   # delete all
```

## Undo changes

Pick the tool by where the change is: in your files, staged, committed locally, or already pushed.

```bash
git restore file.php              # throw away unstaged edits to a file
git restore --staged file.php     # unstage, keep the edits
git restore --source=HEAD~2 file.php  # bring a file back from 2 commits ago

git reset --soft HEAD~1           # undo last commit, keep changes staged
git reset HEAD~1                  # undo last commit, keep changes unstaged
git reset --hard HEAD~1           # undo last commit and delete its changes
git reset --hard origin/main      # make your branch match GitHub exactly

git revert <commit>               # new commit that undoes an old one (safe after push)
git clean -fd                     # delete untracked files and folders
git reflog                        # every place HEAD has been: find lost commits here
```

| Situation | Command |
| --- | --- |
| Edited a file, want it back | `git restore file` |
| Staged by mistake | `git restore --staged file` |
| Bad commit, not pushed | `git reset --soft HEAD~1` |
| Bad commit, already pushed | `git revert <commit>` |
| Lost a commit after reset | `git reflog`, then `git reset --hard <id>` |

`reset --hard` and `clean -fd` delete work for good, so run `git status` first.

## Logs, diffs, tags and .gitignore

Look before you change anything: log shows history, diff shows exact lines.

```bash
git log --oneline --graph --all   # compact history with branches
git log -p file.php               # history of one file with its changes
git log --author="Alex"            # commits by one person
git log --since="2 weeks ago"     # recent commits
git show <commit>                 # one commit in full
git blame file.php                # who last changed each line

git diff                          # unstaged changes
git diff --staged                 # staged changes (what will be committed)
git diff main..feature/cart       # what a branch adds over main
```

Tags mark releases.

```bash
git tag                           # list tags
git tag -a v1.0.0 -m "First release"  # annotated tag on the current commit
git push origin v1.0.0            # send one tag
git tag -d v1.0.0                 # delete locally
git push origin --delete v1.0.0   # delete on GitHub
```

A `.gitignore` file keeps secrets and build output out of the repo.

```gitignore
.env
.env.*
node_modules/
vendor/
.next/
dist/
storage/*.key
*.log
.DS_Store
```

If a file was committed before you ignored it, untrack it with `git rm --cached .env`, then commit. A secret that was ever pushed should be changed, because it stays in history.

## Pull requests and team workflow

Main stays deployable; every change reaches it through a branch and a reviewed pull request.

1. Update main: `git switch main && git pull`
2. Make a branch named for the work: `git switch -c feature/whatsapp-orders`
3. Commit in small steps with clear messages.
4. Catch up with main before you open the PR: `git fetch && git rebase origin/main`
5. Push: `git push -u origin feature/whatsapp-orders`
6. Open a pull request on GitHub (or `gh pr create`), describe what and why, ask for a reviewer.
7. Fix review comments with new commits and push again; the PR updates itself.
8. Merge when checks pass and it is approved (squash merge keeps main tidy).
9. Clean up: `git switch main && git pull && git branch -d feature/whatsapp-orders`

Branch names that teams use often: `feature/…`, `fix/…`, `hotfix/…`, `chore/…`, `docs/…`.

On GitHub, protect main under Settings > Branches: require a pull request, at least one approval and passing checks before merge.

## Resolve conflicts

A conflict means two branches changed the same lines; you choose what stays.

```bash
git merge main                    # or git rebase main; Git stops at the conflict
git status                        # lists files marked "both modified"
# open each file and edit the marked part:
# <<<<<<< HEAD
# your version
# =======
# their version
# >>>>>>> main
git add file.php                  # mark it resolved
git commit                        # finish a merge
git rebase --continue             # or finish a rebase
git merge --abort                 # or give up on the merge
git checkout --theirs file.php    # take their whole version of a file
git checkout --ours file.php      # keep your whole version
```

During a rebase, ours and theirs swap: ours is main and theirs is your branch. VS Code shows Accept Current, Accept Incoming and Accept Both above each conflict, which is the easiest way to pick. Run the tests after resolving, before you push.

## GitHub CLI (gh)

`gh` does GitHub work from the terminal: repos, pull requests, issues and Actions.

```bash
gh auth login                     # sign in once (choose SSH)
gh repo create my-app --private --source=. --push  # new GitHub repo from this folder
gh repo clone user/repo           # clone by name
gh repo view --web                # open the repo in the browser

gh pr create --fill               # open a PR from the current branch
gh pr list                        # open PRs
gh pr checkout 42                 # check out PR #42 locally to test it
gh pr view 42 --web               # open a PR in the browser
gh pr review 42 --approve         # approve a PR
gh pr merge 42 --squash --delete-branch  # squash merge and delete the branch

gh issue create                   # new issue
gh issue list --assignee @me      # your issues
gh run list                       # recent GitHub Actions runs
gh run watch                      # follow a running workflow
```

## Deploy from GitHub to a server

A deploy key gives one server read-only access to one private repo, so you never put your personal key on a server.

On the server (an EC2 instance, for example):

```bash
ssh-keygen -t ed25519 -C "deploy@my-app" -f ~/.ssh/my_app_deploy -N ""  # key with no passphrase
cat ~/.ssh/my_app_deploy.pub     # copy this public key
```

In GitHub, open the repo, then Settings > Deploy keys > Add deploy key. Paste the key and leave Allow write access off.

Back on the server, tell SSH to use that key for GitHub, then clone:

```bash
cat >> ~/.ssh/config <<'EOF'
Host github-my-app
  HostName github.com
  User git
  IdentityFile ~/.ssh/my_app_deploy
  IdentitiesOnly yes
EOF

ssh -T git@github-my-app                                # test the key
git clone git@github-my-app:user/my-app.git /var/www/my-app
```

Each later deploy pulls the new code and rebuilds:

```bash
cd /var/www/my-app
git fetch origin
git reset --hard origin/main      # match GitHub exactly (server holds no edits)
composer install --no-dev --optimize-autoloader   # Laravel
php artisan migrate --force
npm ci && npm run build           # Next.js or front end assets
```

Keep `.env` on the server only, never in the repo. Each repo needs its own deploy key, because GitHub lets a key be used on one repo only. When manual deploys get repetitive, a GitHub Actions workflow can run these same steps over SSH on every push to main.

## Copy files from your PC to EC2

With port 22 open, `scp` copies files over SSH in one command; with port 22 closed, go through S3.

Before the first copy:

```bash
chmod 400 key.pem                 # SSH refuses a key file others can read
```

The instance’s security group must allow inbound port 22 (SSH) from your IP.

Copy from your PC to EC2 (run these on your PC):

```bash
scp -i key.pem site.zip ubuntu@YOUR_IP:~                    # file to your home folder
scp -i key.pem site.zip ubuntu@YOUR_IP:/var/www/            # file to a set path
scp -i key.pem -r my-folder ubuntu@YOUR_IP:~                # whole folder (-r)
```

Don’t forget the colon after the IP: `:~` means your home folder on the server.

Copy from EC2 back to your PC:

```bash
scp -i key.pem ubuntu@YOUR_IP:~/backup.zip .                # file into the current folder
scp -i key.pem -r ubuntu@YOUR_IP:~/logs ./logs              # whole folder
```

`rsync` copies only what changed, so it is faster for repeat uploads:

```bash
rsync -avz -e "ssh -i key.pem" my-folder/ ubuntu@YOUR_IP:~/my-folder/
```

Zip a folder first to send one file, then unzip it on the server:

```bash
zip -r site.zip my-folder         # on your PC
sudo apt install unzip            # on EC2, once
unzip site.zip -d ~/site          # on EC2: extract into ~/site
```

Without port 22 (you use Session Manager), copy through an S3 bucket. The instance needs an IAM role with S3 access.

```bash
aws s3 cp site.zip s3://your-bucket/           # on your PC: upload
aws s3 cp s3://your-bucket/site.zip ~/         # on EC2: download

aws s3 cp ~/backup.zip s3://your-bucket/       # on EC2: upload
aws s3 cp s3://your-bucket/backup.zip .        # on your PC: download
aws s3 cp my-folder s3://your-bucket/my-folder --recursive  # a whole folder
```
