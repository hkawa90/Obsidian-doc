
## Install
```bash
sudo apt update && sudo apt install tmux
```

```bash
# 新しいセッションを名前workで始める
tmux new -s work
```

```bash
# セッションworkへアタッチします（復帰させる）
tmux attach -t work
```

## よく使う基本操作
tmuxでは最初に Ctrl + b を押してから、次のキーを押します。

- デタッチ（作業を残したまま抜ける）: Ctrl + b のあと d
- セッション一覧の確認: tmux ls
- セッションの終了: tmux内で exit と入力（または Ctrl + d）
- 画面の縦分割 / 横分割: Ctrl + b のあと %（左右） / "（上下）

