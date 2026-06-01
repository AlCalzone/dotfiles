# dotfiles

Personal git command aliases, shared across machines.

`.gitconfig-aliases` defines: `git gud`, `git changelog`, `git clean-squashed`,
`git sync`, plus helpers `git default-branch` and `git clean-orphans`
(required by `gud`/`clean-squashed`). They're git aliases, so they work
identically in bash and zsh — no shell-specific setup.

## Install on a new machine

```sh
git clone <your-remote> ~/dotfiles
ln -sf ~/dotfiles/.gitconfig-aliases ~/.gitconfig-aliases
git config --global --add include.path '~/.gitconfig-aliases'
```

Verify:

```sh
git config --get-regexp '^alias\.'   # should list gud, changelog, etc.
```

## Requirements

- `git changelog` pipes to the VS Code CLI (`code`) — ensure it's on `PATH`.
- `git sync` expects a remote named `upstream`.
