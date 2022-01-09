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

**~/**  
├── .config  
├── .local  
├── .ssh -> ~/cloud/.ssh  
├── .vpn -> ~/cloud/.vpn  
├── code  
├── cloud  
├── documents  
├── downloads  
├── pictures  
├── scripts  
│   ├── git  
│   └── os-setup  
├── univ  
└── work  

**~/.config/**  
├── autostart  
├── chezmoi  
├── flameshot  
├── kitty  
├── neofetch  
├── nvim  
├── pamac  
└── xfce4  

**~/cloud/**  
├── .config  
│   └── surfing-keys  
├── .ssh  
└── .vpn  


# Packages

[Arch packages](https://github.com/edvein-rin/dotfiles/blob/main/home/.chezmoiscripts/run_once_10_install_arch_packages.sh.tmpl#L3)  
[Aur packages](https://github.com/edvein-rin/dotfiles/blob/main/home/.chezmoiscripts/run_once_20_install_aur_packages.sh.tmpl#L3)  
[Snap packages](https://github.com/edvein-rin/dotfiles/blob/main/home/.chezmoiscripts/run_once_30_install_snap_packages.sh.tmpl#L3)
