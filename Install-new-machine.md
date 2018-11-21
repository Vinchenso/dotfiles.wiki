# Installation Notes

## Install VM 

* Don't use docker and vagrant - TUI and added complexity

* Follow the instruction in the following [link](https://www.lifewire.com/g00/run-ubuntu-within-windows-virtualbox-2202098?i10c.referrer=https%3A%2F%2Fwww.google.co.za%2F) to install Ubuntu/Mint image using virtual box
* Install zsh before installing Rails and make default shell 
`sudo apt-get install zsh` &&
`chsh -s /usr/bin/zsh`
* Use GoRails Guides to install Rails,DB,ruby,rbenv in the this [link](https://gorails.com/setup/ubuntu/16.04) (No DB passwords)
* Use build script to setup dev

---
## Configure VM for Dev

* Git clone Dotfiles
* Export Directories ie home/old/zsh -> home/new/zsh
* Dotfile symlinks `ln -sf Target Link`
* Install Zsh & Plugins (refer to .zshrc)
* Spaceship theme(manual with patched presets fonts in spaceship repo)
* Install Vim with all flags (py and lua)  
* Apt install vim-nox, xclip
* Install latest tmux
* Create ssh-key
* FZF 
* Install Ag
* Gogh Terminal themes
* Add Gnome3 + Gnome extenstions and osXArc Darker theme
* Install Yarn [Link](https://yarnpkg.com/lang/en/docs/install/#debian-stable)
* Install Vscode [Link](https://code.visualstudio.com/docs/?dv=linux64_deb)


---
## Configure VM for Dev

* Git clone Dotfiles
* Dotfile symlinks `ln Target Link`
* Gogh Terminal themes - [Github](https://github.com/Mayccoll/Gogh)
* Install Fish shell `sudo pacman -S fish`
* Make Fish default shell chsh -s `which fish`
* Install SpaceFish - [Github](https://github.com/matchai/spacefish)
* Install NVM and fish wrappers
[Github install link](https://github.com/creationix/nvm)
`omf install https://github.com/FabioAntunes/fish-nvm`
`omf install https://github.com/edc/bass`
* Install Ripgrep
* Install latest tmux