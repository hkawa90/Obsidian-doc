# Git

## Command

### Clone

リポジトリを複製するためのコマンド.

#### depth

最新の指定した数のコミットを取得する. ビルドだけが目的なら`--depth 1`とすれば、時間と容量の節約になる.


## Usage

### Listing
- commit間のファイル一覧
```sh
# ファイル名だけなら --name-only をつける
git diff --stat 261c16e65027dadc37836ba073a1cec61074688b HEAD
 .github/workflows/deploy.yml                              |   56 +
 .gitignore                                                |    3 +
 MyDoc/.obsidian/app.json                                  |    1 +
 MyDoc/.obsidian/appearance.json                           |    1 +
 MyDoc/.obsidian/core-plugins-migration.json               |   30 +
 MyDoc/.obsidian/core-plugins.json                         |   20 +
 MyDoc/.obsidian/graph.json                                |   22 +
```

## 用語

### Origin

> Originは、GitHubで利用可能なリモートリポジトリに付けられる名前です。

### Master

> Masterは、git用語でデフォルトのブランチの名前です。 git で新しいリポジトリが作成されるたびに、git はデフォルトのブランチ名を「Master」とします。

### Head

> 現在のチェックアウトブランチへの最新のコミットはHEADで示される。