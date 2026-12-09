# Dotfiles

Shell, git, tmux, herdr and editor config for my macOS and Linux machines, managed with
[GNU Stow](https://www.gnu.org/software/stow/).

## Getting started

```sh
curl -fsSL https://raw.githubusercontent.com/iantruslove/dotfiles/master/bootstrap | sh
```

This installs git and stow, clones the repo to `~/.dotfiles`, and stows every package. Files it
would replace are moved to `~/.dotfiles-backup/<timestamp>/`. It ends by listing anything you need
to do by hand. Usually that's:

- `chsh -s "$(command -v zsh)"`
- Create `~/.git_identities/.gitconfig` (see [Git identities](#git-identities)). Git won't
  commit until you do.
- In tmux, press `<prefix> I` to install plugins.
- On macOS, run `brew bundle` to install the tools and apps in the `Brewfile`.

## Getting up to date

```sh
~/.dotfiles/sync   # pull (fast-forward only), restow, prune stale links, list follow-ups
update             # OS and package updates, including brew bundle on macOS
```

Both are safe to run again.

## Packages

| Package | Contents |
|---------|----------|
| `main`  | Shared environment, aliases, functions, git, ssh, terminals, `~/bin` |
| `zsh`   | zsh config. Plugins are listed in `.zsh_plugins.txt` and managed by antidote. |
| `bash`  | bash config, for machines without zsh |
| `tmux`  | tmux config (prefix `C-z`) |
| `herdr` | herdr config, ported from tmux (prefix `C-z`), plus herdr-plugins config |
| `spacemacs` | `~/.spacemacs.d/init.el` and org helpers |

Restow one package with `stow -R <pkg>`, remove one with `stow -D <pkg>`. `--no-folding` keeps
directories like `~/bin` real, holding symlinks.

## Machine-local config

These stay out of git:

- `~/.site/`: every executable file in it is sourced at the end of shell startup.
- `~/.ssh/*.config`: included by `~/.ssh/config`.
- `main/.env.secrets`, `main/.env.secrets.sh`: sourced if present (gitignored).
- `~/.spacemacs.d/local.el`: per-machine Emacs settings, such as `org-directory`.

### Git identities

`user.useConfigOnly` is set, so each repo has to choose an identity. Define identities in
`~/.git_identities/.gitconfig`:

```ini
[user "github"]
    name = Ian Truslove
    email = you@example.com
    signingkey = <keyID>
    gpgsign = true
```

Then choose one per repo with `git identity github`.

### herdr-plugins

Clone herdr-plugins to `~/projects/herdr-plugins`, run `./install.sh --no-keys` there (the key
bindings are already in this repo), then run `acli jira auth login`. For the Bitbucket column,
store the API token in the keychain:

```sh
security add-generic-password -U -s sbx-bitbucket-api-token -a <username> -w
```
