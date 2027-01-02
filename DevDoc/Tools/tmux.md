tmuxはターミナル・マルチプレクサであり、1つのスクリーンから多数のターミナルを作成し、アクセスし、制御することができる。

Windowはptyと紐づけられていて、Paneはスクリーンをある領域を指す。

![](https://www.youtube.com/watch?v=nTqu6w2wc68&t=24s)

```sh
brew install tmux
```

- [GitHub - tmux/tmux: tmux source code](https://github.com/tmux/tmux)
	- [Home · tmux/tmux Wiki · GitHub](https://github.com/tmux/tmux/wiki)
- [tmuxを必要最低限で入門して使う #MacOSX - Qiita](https://qiita.com/shin-ch13/items/9d207a70ccc8467f7bab)
- [便利なtmuxの使い方をまとめてみる](https://zenn.dev/azunasu/articles/25d9999ca0fb96)
## Configuration
`.tmux.conf`で設定する. 
- [.tmux.confの設定 #tmux - Qiita](https://qiita.com/youichiro/items/dd54c38c2f3873348c78)
- [【.tmux.conf】tmuxの設定ファイルの解説 | タナビボ\~田中太郎の備忘録\~](https://tanakatarou.tech/25/)
```
# prefixキーをC-aに変更する
set -g prefix C-a

# デフォルトのprefixキーC-bを解除する
unbind C-b

# 256色モードを有効にする
set-option -g default-terminal screen-256color
set -g terminal-overrides 'xterm:colors=256'

# ステータスラインの色を変更
setw -g status-style fg=colour255,bg=colour234

# マウス操作を有効にする
set-option -g mouse on

```

### Keybindings
![[gexplorer_tmux.png]]
- [tmuxチートシート #tmux - Qiita](https://qiita.com/nmrmsys/items/03f97f5eabec18a3a18b)