```
LANG=C xdg-user-dirs-update --force
https://discuss.kde.org/t/kde-neon-6-fcitx5-mozc/14387

sudo apt install fcitx5-mozc kde-config-fcitx5 # (1)
sudo apt remove --purge im-config # (2)
echo "XMODIFIERS=@im=fcitx" | sudo tee /etc/environment.d/fcitx5-xmodifiers.conf # (3)
export XMODIFIERS=@im=fcitx
   /etc/environment.d/

instll pkg: fonts-liberation

docker:https://kinsta.com/jp/blog/install-docker-ubuntu/ 3. インストールスクリプトを使ってDockerをインストールする
$ curl -fsSL https://get.docker.com/ | sh
grep docker /etc/group
docker:x:997:
sudo usermod -aG docker kawa90

blkid
/dev/nvme0n1p6: UUID="9ce52a2e-8b12-4a2d-8516-7fba2621648b" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="f810233c-70d1-4450-8b04-402d71fe0130"
mkdir /media/kawa90/
chown kawa90:kawa90 /media/kawa90
mkdir /media/kawa90/nvm
 
vi /etc/fstab
UUID=9ce52a2e-8b12-4a2d-8516-7fba2621648b /media/kawa90/nvm ext4 defaults 0 3

# dropdown terminal for KDE
sudo apt-get install yakuake
# Download input-remapper
wget https://github.com/sezanzeb/input-remapper/releases/download/2.0.1/input-remapper-2.0.1.deb
sudo dpkg -i input-remapper-2.0.1.deb
# Develop env.
sudo apt install build-essential gcc g++ make libtool texinfo dpkg-dev pkg-config libssl-dev
# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. $(HOME)/.cargo/env
cargo install cargo-binutils cargo-generate
rustup component add llvm-tools-preview clippy rustfmt
# rust-analyzer拡張機能をインストール
code --install-extension rust-lang.rust-analyzer
# CodeLLDB 拡張機能をインストール
code --install-extension vadimcn.vscode-lldb

# VSCode extension
code --install-extension ms-ceintl.vscode-language-pack-ja gruntfuggly.todo-tree shd101wyy.markdown-preview-enhanced
# Net-tools
 sudo apt install net-tools
 # Net-tools
 sudo apt install net-tools

# JS(Javascript)
## Nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
. $HOME/.bashrc
nvm install stable
npm update
## PNPM
curl -fsSL https://get.pnpm.io/install.sh | sh -
 ## ESLint
 npm install -g eslint

# fonts
mkdir .fonts
## Google monaspace
wget https://github.com/githubnext/monaspace/releases/download/v1.101/monaspace-v1.101.zip
unzip monaspace-v1.101.zip
mv monaspace-v1.101/fonts/variable/* $HOME/.fonts/
rm -rf monaspace-v1.101
## Cica
wget https://github.com/miiton/Cica/archive/refs/tags/v5.0.1.zip

## プログラミングフォント 白源 (はくげん／HackGen)
wget https://github.com/yuru7/HackGen/releases/download/v2.9.0/HackGen_NF_v2.9.0.zip
mv HackGen_NF_v2.9.0/*.ttf $HOME/.fonts
rm -rf HackGen_NF_v2.9.0
## Noto_Sans_JP
## Manual Download from https://fonts.google.com/noto

sudo fc-cache -fv $HOME/.fonts

# OpenSSH client/server
apt-get install openssh-client openssh-server

# Emacs
cat << EOF >>  $HOME/.Xresources
Emacs*useXIM: false
EOF

sudo apt-get install emacs-mozc emacs-mozc-bin


# Autostart script
mkdir $HOME/.local/bin
touch $HOME/.local/bin/autostart_chrome.sh
cat << EOF >> $HOME/.local/bin/autostart_chrome.sh
#!/bin/bash
  
google-chrome --window-name='Chrome Develop' --profile-directory="Profile 3"
EOF
chmod a+x $HOME/.local/bin/autostart_chrome.sh
# Add script to autostart manager


# Git
git config --global user.name "Hideo Kawamura"
git config --global user.email Hideo.90.Kawamura@gmail.com

cat - << EOF >> $HOME/.local/bin/autostart_chrome.sh
#!/bin/bash  
    
google-chrome --window-name='Chrome Develop' --profile-directory="Profile 3" --user-data  
-dir="${HOME}/.chrome_session/2" --window-size=2044,1138 --window-position=0,1450  
google-chrome --window-name='Chrome Normal' --window-size=741,970 --window-position=0,0
EOF

# X2GO Server side
apt install x2goserver
# X2GO Client side
apt install x2goclient

# Wireshark
apt install wireshark
sudo dpkg-reconfigure wireshark-common

Yesを選択
sudo usermod -a -G wireshark kawa90

# AMD driver
sudo apt-get install ./amdgpu-install-VERSION.deb

os_release() {  
       if [[ -r  /etc/os-release ]]; then  
               . /etc/os-release  
               PKGUPDATE=  
  
               case "$ID" in  
               ubuntu|linuxmint|debian|neon)

amdgpu-install -y --accept-eula --usecase=graphics

# Emacs lsp-mode [emacsのlanguage serverをEglotに乗り換える - みつきんのメモ](https://mickey-happygolucky.hatenablog.com/entry/2024/03/17/101554)

sudo apt install python3-pip
pip3 install --user python-lsp-server
sudo apt install clangd
npm install -g vscode-html-languageservice

sudo snap install marksman
sudo apt install clangd


```
![[Screenshot_20240601_203731.png]]
## Config
- [Ubuntu 24.04 LTSでもUSキーボードのAlt-L/Alt-Rで入力切替をする](https://zenn.dev/suree/articles/7768f5b6b871b2)

## Recovery

```
sudo grub-install /dev/sdX
```