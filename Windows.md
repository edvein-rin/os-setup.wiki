# Overview
Windows 10 Pro 64 bit. No spying, useless background processes and other trash. Besides that - nothing special.

# Preparation

#### 1. Download [Windows 10 Pro x64 ISO](https://windows64.net/windows-10-x64-skachat-torrent/sborki/).
#### 2. Burn the ISO on USB stick:  
**On Linux:**  
```shell
sudo dd bs=4M if=[/path/to/windows.iso] of=/dev/sd[drive letter] status=progress oflag=sync
```  
Where `[drive letter]` is the letter of your removable device. Please note that it is the **device** (e.g. /dev/sdb), and **not** the partition number (e.g. /dev/sdb1).  
To find which drive letter it might be write:
```shell
sudo fdisk -l 
```  
**On Windows:**  
Use [Rufus](http://rufus.ie/en/).

# Installation
Default Windows install.

- Use single partition (only disk C:)! :satellite:     
— *Why?*  
— Because you will get into space troubles :space_invader:  

After installing you may need run at Linux `sudo update-grub` for Windows to appear in grub.

## Configuration
Nothing is automated yet. Chezmoi, Chocolatey and Boxstarter could solve this.

#### 1. Install programs:

Firefox
VS Code
Discord
Skype
Telegram
Slack
Spotify
VLC
Zoom
Mega

AutoHotkey
Bulk Rename Utility
EyeLeo
WinDirStats

FL Studio, Synthesia

Anki
Voracious
KanjiTomo

Steam
Valorant
Keyboard Splitter
Radmin VPN

#### 2. Install drivers using [Snappy Driver Installer](https://sdi-tool.org/download/).

#### 3. Set up Firefox:
1. Login in Firefox Sync.
2. Bitwarden sign in.
3. Sync YomiChan [settings](https://gist.github.com/edvein-rin/08c58d56e7b12e9447db50b250497cb7) and [dictionaries](https://foosoft.net/projects/yomichan/#dictionaries).
4. Sync STG [pages](https://gist.github.com/edvein-rin).
5. Sync SurfingKeys [config](https://gist.github.com/edvein-rin/101b59b2158bb32ebb1735474ad6c615).
6. Customize toolbar: icons in order, remove header.
7. Login in Google accounts.

#### 4. Login in apps:
1. Telegram
2. Slack
3. [Spotify](https://github.com/mrpond/BlockTheSpot)
4. Mega
5. Discord
6. Skype