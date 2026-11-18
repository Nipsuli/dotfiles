# dotfiles

My config files: shell, git, editors, terminal, and a few macOS settings. Feel
free to copy anything useful; suggestions are welcome.

## Install

```sh
xcode-select --install   # git, on a new Mac
git clone https://github.com/Nipsuli/dotfiles.git
cd dotfiles
EMAIL=<your email> ./install
```

| Command | What it does |
| --- | --- |
| `./install` | Creates SSH keys, sets up git with SSH commit signing, uploads the key to GitHub, and links the config files. macOS only for now |
| `./install doctor` | Checks the links, keys, and commit signing |

This repository installs no tools. I install mine through a separate, private
repository that manages my machines. The config expects these to be on PATH:
`git`, `gh` (to upload the SSH key; without it, the installer says where to
add the key by hand), `zsh`, `starship`, `direnv`, `fzf`, `mise`, `vim`,
`neovim`, `tmux`, `ghostty`, and `zed`.

## Layout

| Path | Contents |
| --- | --- |
| `dotfiles/` | Config files, linked into place by `./install` |
| `dotfiles/mise/env.sh` | PATH order for mise shims, linked as `~/.config/mise/env.sh` |
| `scripts/` | Small helper scripts, linked into `~/bin` |

## Notes

- Commits are signed with the machine's SSH key, which the installer uploads to
  GitHub as a signing key.
- Scripts are checked with [ShellCheck](https://github.com/koalaman/shellcheck)
  and follow Google's
  [Shell Style Guide](https://google.github.io/styleguide/shellguide.html).
