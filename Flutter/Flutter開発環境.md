
### Docker

#### cirruslabs/flutter
このイメージではAndroid SDKはありますが、Linux toolchainがないので、Web/Android開発用と思われます。
###### Install
```shell
docker pull ghcr.io/cirruslabs/flutter:3.44.0
```
上記docker imageは[cirruslabs/docker-images-flutter: Docker Images for Flutter](https://github.com/cirruslabs/docker-images-flutter)からとなります。
##### Run
```shell
docker run --rm -it -v ${PWD}:/build --workdir /build ghcr.io/cirruslabs/flutter:3.44.0 flutter test
```

#### Ubuntu26ベースのDockerイメージ
WSL2でWaylandベースのUbuntu 26.04（LTS）環境を動かす場合、「Dockerイメージ側（Dockerfile）でWayland/Mesa系ライブラリと環境変数を整える」**ことと、**「実行時（Compose / `docker run`）にWSLgのソケットとGPUをマウントする」ことをセットにするのが定番です。
###  参考 
- [04.環境構築｜Flutter実践入門](https://zenn.dev/kazutxt/books/flutter_practice_introduction/viewer/06_chapter1_environment)
- [【Flutter入門 第7回】Flutter 環境構築から Hello World まで ― はじめての Flutter アプリ #初心者 - Qiita](https://qiita.com/kotaro_ai_lab/items/e324df7869b16264ae2f)
- [【Flutter】Android Studioで開発環境を用意する方法（Windows編）｜Code for Fun](https://codeforfun.jp/how-to-set-up-flutter-environment-with-android-studio-on-windows/)
- [個人スマホアプリリリース方法まとめ【第2回・Flutter環境構築編】｜YM](https://note.com/clever_dahlia456/n/n1b0a5f2f9b33)
- [Flutter開発環境をDockerで構築し、Androidアプリを実行する方法(Mac/Windows) #Docker - Qiita](https://qiita.com/ozuaq/items/12bca991cbad9e18302e)
- [Docker上にflutter開発環境を構築する(Linux)](https://zenn.dev/ysuito/articles/69af1203be532d)

- ![](https://www.youtube.com/watch?v=rr68wYe68Yw)
- 