
- [WSL 2 で Linux ディスクのマウントを開始する | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/wsl/wsl2-mount-disk)

## Manage

- Update [Windows 11 で WSL2 カーネルを更新する方法 - The Windows Club Blog](https://thewindowsclub.blog/how-to-update-wsl2-kernel-on-windows-11/)
```
wsl --version
wsl --update
wsl --version
```
 - [WSL 2 で Linux ディスクのマウントを開始する | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/wsl/wsl2-mount-disk)
```powershell
 GET-CimInstance -query "SELECT * from Win32_DiskDrive"
 wsl --mount \\.\PHYSICALDRIVE0 --bare
```

### Mount VHDx Disk

- [WSL2で追加できるVHDを作って保存先にしたい #vhd - Qiita](https://qiita.com/Sapphirus9/items/59075f1eba781c9b1330)

```PS
$Env:WSL_VHDX="e:\\wsl.vhdx"
# ディスクの管理で「VHD の切断」を行っていないと使用中となり、アタッチできません。
wsl --mount --vhd $Env:WSL_VHDX --bare
```
wsl:
```
> lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 388.6M  1 disk
sdb      8:16   0     4G  0 disk [SWAP]
sdc      8:32   0   500G  0 disk
└─sdc1   8:33   0    16M  0 part
sdd      8:48   0   256G  0 disk /snap
                                 /mnt/wslg/distro
                                 /
suoo fdisk /dev/sdc
# Add new partition command: n
# write command: n
sudo mkfs -t ext4 /dev/sdc2
```

ps:
```
wsl --unmount wsl.vhdx
wsl --mount --vhd $Env:WSL_VHDX --partition 2 --name wsl_vhdx_hdd
ディスクは '/mnt/wsl/wsl_vhdx_hdd' として正常にマウントされました。
注: /etc/wsl.conf で automount.root 設定を変更した場合、場所は異なります。
ディスクのマウントを解除してデタッチするには、'wsl.exe --unmount \\?\D:\wsl.vhdx' を実行してください。
```
ここでのマウントは一時的なので [~/.profileにマウントコマンドを登録](https://zenn.dev/dozo/articles/97c539708842ca#~%2F.profile%E3%81%AB%E3%83%9E%E3%82%A6%E3%83%B3%E3%83%88%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E7%99%BB%E9%8C%B2)

```sh
if [ ! -d /mnt/wsl/Debian ]; then
  # Write-Output "\\.\PhysicalDrive$((Mount-VHD -Path <pathToVHD> -PassThru | Get-Disk).Number)"
  /c/Windows/System32/wsl.exe --mount "C:\work\Debian.vhdx" --name Debian --vhd
fi
```

### Browser設定をしておく
- [WSL2 内から起動するブラウザを Windows 側のブラウザにする方法（$ gh repo view --web 時などで） - 約束の地](https://obel.hatenablog.jp/entry/20220102/1641067200)
```sh
export BROWSER="/mnt/c/Program\ Files/Google/Chrome/Application/chrome.exe"
```
## Tips

- [WSLがrootで起動してしまう現象](https://zenn.dev/ohno/articles/48ed2935c5094f)
- [【Windows10/WSL Ubuntu】exeファイルを実行する | The modern stone age.](https://www.yokoweb.net/2018/03/08/windows10-wsl-exe-execute/)
  WSL上でWindowsのEXEが実行できる
- [﻿WSLディストロ間でファイルコピー(rsync)する #WSL2 - Qiita](https://qiita.com/shigeokamoto/items/b5a15355647325cd07de)
- [WSL2でデフォルトのディストリビューションを変更する #WSL2 - Qiita](https://qiita.com/honda28/items/376c878a7706cd531801)
- [WSLの不要なディストリビューションを消す](https://zenn.dev/takaha4k/articles/b3a8efe498eed3)
- [wsl2で別のディストリビューションのファイルを閲覧する](https://zenn.dev/creationup2u/articles/1beb06c5f16447)

## Articles

- [【複数ファイル対応版】VSCode+WSL2+Cmake+Clang+LLDBでWindows10にC/C++開発環境を構築する #CMake - Qiita](https://qiita.com/slangsoft/items/cfbb8e716bb7658a14cb)

## WSL

```
# ディストロの表示
wsl -l -v
wsl --list --verbose
# ディストロ選択して起動
wsl -d {distro}
# ディストロ削除
wsl --unregister {distro}
# 既定のディストロ選択
wsl -s {distro}
# コマンド実行
## HOMEをworking directoryとしてemacs起動
wsl ~ emacs
```

## Ubuntu

```
sudo apt-get update

sudo apt-get install git
```

## Misc

- WSL上のGUIをWindowsから直接起動

```cmd
# `wsl -d'のオプション名はwsl -1 -vの起動したいdistro名称をいれる
cmd /c wsl -d Ubuntu-22.04  -- export DISPLAY=:0; emacs
```

## 類似

- [Android™️ 用 Windows サブシステム | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/android/wsa/)

## News

- [「Windows Subsystem for Linux」がv2.0.0に、多数の試験機能を追加 - 窓の杜](https://forest.watch.impress.co.jp/docs/news/1532311.html)