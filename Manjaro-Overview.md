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
├── pictures  
└── xfce4  

**~/cloud/**  
├── .config  
│   └── surfing-keys  
├── .ssh  
└── .vpn  


# Packages

### Base :computer:
**Pacman:**
chezmoi, lastpass-cli, kitty, zsh, p10k
make, base-devel, yay, exa, neofetch, tig, github-cli, ncdu,
ttf-jetbrains-mono,
vim, nvim, npm, docker, docker-compose,
Telegram, Discord, qbitTorrent, VLC, Flameshot  
**AUR:** megasync, rofi-power-menu, skypeforlinux-stable-bin, slack-desktop,
spotify, rust, spotify-adblock  
**Snap:** code

### Work Edition :briefcase:
**Pacman:** dbeaver, sqlitebrowser, pgadmin, Opera  
**AUR:** google-chrome, libpdfium-nojs

### Home Edition :desktop_computer: 	
**Pacman:** krita, jupyter-notebook, libreoffice-still