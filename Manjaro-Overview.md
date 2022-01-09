# Rice
|||
|--|--|
| OS | Manjaro |
| Desktop Environment | XFCE |
| Desktop Manager | gdm + gdm-tools-git? |
| Window Manager | xfce + devilspie? |
| Compositor | xfce-compositor |
| Panel | xfce-panel |
| Navigation | rofi + power-menu |
| File Manager | Thunar |
| Terminal | Kitty |
| Shell | zsh + p10k |
| Theme | Gruvbox Material |
| Dot Files Manager | chezmoi |

# Folder Tree Structure
Described in details in [dotfiles' README](https://github.com/edvein-rin/dotfiles/blob/main/README.md#folder-tree-structure).

# Packages

Stored at [`[data.packages]`](https://github.com/edvein-rin/dotfiles/blob/main/home/.chezmoi.toml.tmpl#L23) table at `.chezmoi.toml.templ`:
```go
[data.packages]
  arch = """
    base-devel
    chezmoi
    lastpass-cli
    ...
  """
  ...
```