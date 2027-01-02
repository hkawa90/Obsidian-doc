![[Screenshot_20240526_121135.png]]![[Screenshot_20240526_120903.png]]![[Screenshot_20240526_121210.png]]![[Screenshot_20240526_122430.png]]
インライン入力：
- [Fcitx＋Mozcでインライン入力できなくなったのを直す – 最北端で暮らすSEのknowhow](https://weblog.hirohiro716.com/?p=2415)
### Wayland
electronなどで日本語入力ではWaylandにおいて次のオプション必要
``` text
--enable-features=UseOzonePlatform --ozone-platform=wayland --enable-wayland-ime
```
`/usr/share/applications` or `.local/share/applications`のデスクトップファイルで編集しておく．以下の引数に入れる．
![[Pasted image 20240612194842.png]]
もしくは古いElectronでは

```conf ~/.config/electron13-flags.conf
--enable-features=UseOzonePlatform
--ozone-platform=wayland
--enable-wayland-ime
```

`flatseal`で`obsidian`の`EXTRA_ARGS`に上記を加える
↑
NG
結局
/var/lib/flatpaka以下の`./app/md.obsidian.Obsidian/x86_64/stable/a1f11  
83d8b726af5a71e1a993e5d98139e8b1b9edc53f64892dbbd08a38f11a5/files/bin/obsidian.sh`を直接編集

```shell
if [[ -e "${XDG_RUNTIME_DIR}/${WL_DISPLAY}" || -e "/${WL_DISPLAY}" ]]; then
    echo "Debug: Enabling Wayland backend"
    EXTRA_ARGS+=(
	--enable-features=UseOzonePlatform
	--ozone-platform=wayland
	--enable-wayland-ime
#        --ozone-platform-hint=auto
#        --ozone-platform-hint=auto
#	--enable-features=WaylandWindowDecorations
    ) 
```

