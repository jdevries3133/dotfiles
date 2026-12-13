# Setup

Symlink each file from this repo into its target location. Run from the repo
root; adjust `$PWD` if you cloned somewhere other than `~/repos/dotfiles`.

| File                    | Target                                 | Notes                                                        |
| ----------------------- | -------------------------------------- | ------------------------------------------------------------ |
| `gitconfig`             | `~/.gitconfig`                         |                                                              |
| `gitexcludes`           | `~/.config/git/ignore`                 | `mkdir -p ~/.config/git` first                               |
| `zshrc`                 | `~/.zshrc`                             | Requires [oh-my-zsh](https://ohmyz.sh/#install)              |
| `zshenv`                | `~/.zshenv`                            | Sources `shell_aliases.zsh` via absolute path — update if repo lives elsewhere |
| `shell_aliases.zsh`     | *(sourced by `zshenv`, no link needed)*|                                                              |
| `tmux.conf`             | `~/.tmux.conf`                         |                                                              |
| `opencode.json`         | `~/.config/opencode/opencode.json`     |                                                              |
| `cli.json`              | `~/.config/opencode/cli.json`          |                                                              |
| `aws-config`            | `~/.aws/config`                        |                                                              |
| `cargo-config.toml`     | `~/.cargo/config.toml`                 | Enables sccache; requires `sccache` (e.g. `brew install sccache`) |
| `muttrc`                | `~/.muttrc`                            | Requires `mutt`                                              |
| `mutt_view_attachment.sh` | `~/.mutt/view_attachment.sh`         |                                                              |
| `mailcap`               | `~/.mailcap`                           |                                                              |
| `claude.bash`           | *(no link — run directly or copy into `$PATH`)* | Runs claude-code in Docker                     |
| `opencode/`             | *(unused; agents dir is empty)*        |                                                              |

## Example

```sh
cd ~/repos/dotfiles
ln -s $PWD/gitconfig ~/.gitconfig
# ...repeat per row above
```

## Other dependencies

Install these separately as needed: `tmux`, `mutt`, `zsh`, `bat`, `cargo`,
`sccache`, `kubectl`, `terraform`, `bun`.
