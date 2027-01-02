
## Pre

```
sudo apt update && sudo apt upgrade
```

## Tools
- [wslutilities/wslu: A collection of utilities for Windows Subsystem for Linux](https://github.com/wslutilities/wslu)
  もうメンテナンスされていないようだ
 
- Homebrew
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
(echo; echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"') >> /home/kawa90/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

```
- [[Git]]
- emacs 
	- emacs-gtk
		- Postfix configurationがでたらとりあえず、現状はNo configurationで。
		- [PostfixからGmail経由でメールを送信するための設定メモ | あぱーブログ](https://blog.apar.jp/linux/15439/)
- Gcc/makeやら

```
sudo apt-get install -y build-essential
```
- tree
```
sudo apt-get install -y tree
## brew
brew install tree
```


```
# pnpm
curl -fsSL https://get.pnpm.io/install.sh | sh -
source ~/.bashrc
## brew
brew install pnpm

# nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
## brew
brew install nvm

# Node.js
nvm install stable --latest-npm
nvm alias default stable
```


## Script

```
sudo apt update -y && sudo apt upgrade -y
# build env
sudo apt-get install -y build-essential
# Install bk file
if [ ! -d $HOME/.fonts ]; then
	tar xvzf /mnt/e/Ubuntu22.04.fonts.tgz
fi
if [ ! -d $HOME/work ]; then
	tar xvzf /mnt/e/Ubuntu22.04_bk2.tgz
fi
if [ ! -d $HOME/.ssh ]; then
	tar xvzf /mnt/e/Ubuntu_gpg_ssh_key.tgz
fi
sudo chown -R kawa90 .
git_user=$(git config --list | grep user.name)
git_email=$(git config --list | grep user.email)
if [ -z ${git_user} ]; then
	git config --global user.name "Hideo Kawamura"
fi
if [ -z ${git_email} ]; then
	git config --global user.email hideo.90.kawamura@gmail.com
fi
# brew
if [ -z `which brew` ]; then
	/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
	(echo; echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"') >> /home/kawa90/.bashrc
	eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
fi
# Node.js
if [ -z `which pnpm` ]; then
	brew install pnpm
fi
if [ -z `command -v nvm` ]; then
	brew install nvm
	cat - <<-EOS >> $HOME/.profile
	export NVM_DIR="$HOME/.nvm"
  [ -s "/home/linuxbrew/.linuxbrew/opt/nvm/nvm.sh" ] && \. "/home/linuxbrew/.linuxbrew/opt/nvm/nvm.sh"  # This loads nvm
  [ -s "/home/linuxbrew/.linuxbrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/home/linuxbrew/.linuxbrew/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion
EOS
	source $HOME/.profile
	nvm install stable --latest-npm
	nvm alias default stable
fi

# Eamcs
if [ -z `which emacs` ]; then
	sudo apt install -y emacs-gtk
##  Postfix configurationがでたらとりあえず、現状はNo configurationで。
fi

# Emacs configuration


# Hugo
if [ -z `which hugo` ]; then
	brew install hugo
fi

# Another tools
if [ -z `which tree` ]; then
	brew install tree
fi
if [ -z `which pip` ]; then
	sudo apt install -y python3-pip
fi
if [ -z `which pandoc` ]; then
	brew install pandoc
fi
# Deno
if [ -z `which deno` ]; then
	brew install deno
fi
# Meld(diff GUI tools)
apt-get install -y meld
cat - <<-EOS >> $HOME/.gitconfig
[diff]
        tool = meld
[difftool "meld"]
        cmd = meld $LOCAL $REMOTE
[merge]
        tool = meld
[mergetool "meld"]
        cmd = meld $LOCAL $BASE $REMOTE --auto-merge
EOS
# Render markdown on the CLI
if [ -z `which glow` ]; then
	brew install glow
fi
# file manager
if [ -z `which krusader` ]; then
	sudo apt install -y krusader
fi
# CLI file manager
if [ -z `which ranger` ]; then
	brew install ranger
fi
# GitHub CLI
if [ -z `which gh` ]; then
	brew install gh
fi
# xdg-open for github cli(gh auth login)
if [ -z `which xdg-open` ]; then
	sudo apt install -y xdg-utils
fi
if [ -z `which tmux` ]; then
	brew install tmux
fi
if [ -z `which nu` ]; then
	brew install nushell
fi
if [ -z `which flatpak` ]; then
	sudo apt install flatpak
	sudo apt install gnome-software-plugin-flatpak
	flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
fi
```