# Preparation

#### 1. Download [Manjaro XFCE ISO](https://manjaro.org/downloads/official/xfce/).
#### 2. Burn the ISO on USB stick:  
**On Linux:**  
```shell
sudo dd bs=4M if=[/path/to/manjaro.iso] of=/dev/sd[drive letter] status=progress oflag=sync
```  
Where `[drive letter]` is the letter of your removable device. Please note that it is the **device** (e.g. /dev/sdb), and **not** the partition number (e.g. /dev/sdb1).  
To find which drive letter it might be write:
```shell
sudo fdisk -l 
```  
**On Windows:**  
Use [Rufus](http://rufus.ie/en/).

# OS Installation

#### 1. Boot in Manjaro Live CD
#### 2. Run Welcome Manjaro to start installing OS

- Locale is **ja** :jp: and keyboard is **English (US) Default** :us:
- Encrypt a disk! :lock:  
— *Why?*  
— That's your main protection measure from data being stolen if someone has physical access to your PC.
- Make boot, swap, root and home partitions! :carpentry_saw:   
Don't forget labels and that order of partitions is important. Also leave space for Windows if needed.  

| Label | File System | Mount Point | Size | Flags |
| -- | -- | -- | -- | -- |
| Boot | fat32 | /boot/efi | 512 MiB | boot, esp |
| Swap | linux-swap | | 4 GiB | swap |
| Manjaro | ext4 | / | | root |
| Home | ext4 | /home | ~30 GiB | |
- Set no password for root! :unlock:  
— *Why?*  
— [That's why.](https://help.ubuntu.com/community/RootSudo#Advantages_and_Disadvantages)  
- Set a short password for user! :key:  
— *Why?*  
— If someone has access to your turned on PC you already fucked up and no strong password will ever help. But you will be typing a long password for every sudo you need.  
— *Then what's the point of setting password at all?*  
— Safety from your curious comrads.

# Configuration

#### 1. Sync Dotfiles
Install chezmoi:  
```bash
pacman -S chezmoi
```
Sync chezmoi account:  
```bash
chezmoi init --apply edvein-rin
```

#### 2. Run post install script and follow its instructions:
```bash
sh ~/scripts/os-setup/post-install.sh
```

#### 3. Set Up Firefox:
1. Login in Firefox Sync.
2. LastPass sign in.
3. Sync YomiChan [settings](https://gist.github.com/edvein-rin/08c58d56e7b12e9447db50b250497cb7) and fonts.
4. Sync STG [pages](https://gist.github.com/edvein-rin/12df537778bea03d8f9d534abb7504b4).
5. Sync SurfingKeys [config](https://gist.github.com/edvein-rin/101b59b2158bb32ebb1735474ad6c615).
6. Customize toolbar: icons in order, remove header.
7. Login in Google accounts.

#### 4. Login In Apps:
1. Telegram
2. Slack
3. Spotify
4. Mega
5. Discord
6. Skype

#### 5. Post Cloud Storage Sync (Mega) Installation Process
Run (syncs ssh keys with cloud):
```bash
sh ~/scripts/os-setup/post-mega-login-in-install.sh
```
??? logining in Github and Gitlab accounts ???

# Customization