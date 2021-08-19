## Log

- show history with graph: `git log --graph --abbrev-commit --decorate`

## Tags

- delete a remote Git tag: `git push --delete origin <tag_name>`
- delete a local Git tag: `git tag -d <tag_name>`
- list tags: `git tag -l`

## Commit

- reset last commit: `git reset --soft HEAD~1`

## Submodules

- adding an existing Git repository as a submodule of the repository that we’re working on: `git submodule add <git-repository> [folder-name]`