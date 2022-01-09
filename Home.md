The whole setup is a dual boot **Manjaro** and **Windows 10**.  
**Windows** is for games only and optimized for this purpose in mind.  
**Manjaro** is a main OS and used for everything else that **Windows** is not used for.

Setup is semi-automatic. There are 2 profiles: **home** and **work**.  
Both share the whole installation process, but have different additional apps installed and different browser tabs and accounts synced.

Dotfiles stored at [a github repo](https://github.com/edvein-rin/dotfiles) and managed by [chezmoi](https://github.com/twpayne/chezmoi). Private data (ssh, vpn) is stored at cloud ([Mega](https://mega.nz/)).

### Overall Installation Guide

First of all you need to [install **Manjaro**](https://github.com/edvein-rin/os-setup/wiki/Manjaro-Installation) and then [install **Windows**](https://github.com/edvein-rin/os-setup/wiki/Windows#installation) (if needed). Is simplifies installation process as there is no need to fight with **Windows** for boot manager.

For disk of size **238.47GiB** give **88GiB** for **Manjaro** (**58GiB** Root + **30GiB** Home) and **150GiB** for **Windows** (**60GiB** C: + **90GiB** S:).