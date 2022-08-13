## Log

- show history with graph: `git log --graph --abbrev-commit --decorate`

## Tags

- delete a remote Git tag: `git push --delete origin <tag_name>`
- delete a local Git tag: `git tag -d <tag_name>`
- list tags: `git tag -l`

## Push

- all first-time push on new branches will automatically set the default upstream: `git config --global push.autoSetupRemote true`

## Commit

- reset last commit: `git reset --soft HEAD~1`
- show commits where a particular file was changed: `git log --follow -- <filename>`

## Clone

- avoid "Are you sure you want to continue connecting (yes/no)?": `git clone -c core.sshCommand='ssh -o "StrictHostKeyChecking=no" -o "UserKnownHostsFile=/dev/null"' git@github.com:romitagl/kgraph.git`
 
  or: `git config core.sshCommand "ssh -i /root/.ssh/id_rsa -o 'IdentitiesOnly yes'"`

## Submodules

- adding an existing Git repository as a submodule of the repository that we’re working on: `git submodule add <git-repository> [folder-name]`

## Git Forking Workflow

Fork a repo on GitHub and clone the fork (not the original repo).

Configure the upstream remote in addition to origin. In the example `git@github.com:nolar/kopf.git` is used:

```bash
git remote add upstream git@github.com:nolar/kopf.git
git fetch upstream
```

Sync your main branch with the upstream regularly:

```bash
git checkout main
git pull upstream main --ff
git push origin main
```

Work in the feature branches of your fork, not in the upstream’s branches:

Create a feature branch in the fork:

```bash
git checkout -b feature-x
git push origin feature-x
```

Once the feature is ready, create a pull request from your fork to the main repo.