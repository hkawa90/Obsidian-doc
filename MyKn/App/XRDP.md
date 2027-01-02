
[Advice - how to setup a RDP server on KDE Neon? : r/kde](https://www.reddit.com/r/kde/comments/1ab7mbf/advice_how_to_setup_a_rdp_server_on_kde_neon/)

```
sudo nano /etc/X11/Xwrapper.config

allowed_users=anybody

and

nano ~/.xinitrc

/usr/lib/plasma-dbus-run-session-if-needed startplasma-x11
```

## Xwrapper.config

/etc/X11/Xwrapper.configには、DebianのXサーバーラッパーの動作を決定するフラグの セットが含まれており、/usr/bin/Xとしてシステムにインストールされる。  ラッパーの目的、そしてこの設定ファイルの目的は2つあります。 第1に、健全なセキュリティ・プラクティスを実装することです。  Xサーバーはスーパーユーザー権限を必要とするので、システム上のどのユーザーでも実行できるようにするのは賢明ではないかもしれない。   たとえXサーバーが、一般ユーザーが昇格した特権を得ることを許すという意味で悪用可能でないとしても、Xサーバー用のハードウェア・ドライバが十分に書かれていなかったり、十分にテストされていなかったりすると、バス・ロックアップを引き起こしたり、システムをフリーズさせたりする可能性があります。

### allowed_users
rootonlyはrootユーザーのみがXサーバーを起動できることを示し、consoleはrootまたはTTYが仮想コンソールであるユーザーがXサーバーを起動できることを示し、anybodyはどのユーザーでもXサーバーを起動できることを示す。