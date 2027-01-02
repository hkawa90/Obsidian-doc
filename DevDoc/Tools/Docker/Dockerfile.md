Docker は Dockerfile に書かれた命令を読み込み、自動的にイメージを 構築build します。この Dockerfile とはテキスト形式のファイルであり、イメージを構築するために必要となる、全ての命令を順番通りに記述します。
主要なコマンドは以下の通り。

| [FROM](https://docs.docker.jp/engine/reference/builder.html#from)             | 指定のDocker イメージからレイヤ[^l]を作成                                                                                   |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [COPY](https://docs.docker.jp/engine/reference/builder.html#copy)             | Docker クライアントで操作しているディレクトリから、ファイルを（コンテナのレイヤに）追加                                                              |
| [RUN](https://docs.docker.jp/engine/reference/builder.html#run)               | アプリケーションを `make` で構築                                                                                         |
| [CMD](https://docs.docker.jp/engine/reference/builder.html#cmd)               | コンテナ内で何のコマンドを実行するか指定                                                                                         |
| [WORKDIR](https://docs.docker.jp/engine/reference/builder.html#workdir)       | `Dockerfile` 内で以降に続く `RUN` 、 `CMD` 、 `ENTRYPOINT` 、 `COPY` 、 `ADD` 命令の処理時に（コマンドを実行する場所として）使う 作業ディレクトリを指定します。 |
| [ENTRYPOINT](https://docs.docker.jp/engine/reference/builder.html#entrypoint) | コンテナを 実行ファイルとして処理するように設定できます。                                                                                |
| [ADD](https://docs.docker.jp/engine/reference/builder.html#add)               | 追加したいファイル、ディレクトリ、リモートファイルの URL を `<追加元>` で指定すると、これらをイメージのファイルシステム上のパス `<追加先>` に追加します。                        |
| [LABEL](https://docs.docker.jp/engine/reference/builder.html#label)           | イメージに メタデータを追加します。                                                                                           |
| [ENV](https://docs.docker.jp/engine/reference/builder.html#env)               | 環境変数 `<キー>` に対し、値を `<値>` として設定します。                                                                           |
| [USER](https://docs.docker.jp/engine/reference/builder.html#user)             | USER指定した後のRUN、ENTRYPOINT、CMDの実行はこのユーザ、グループにて実行                                                               |
| [EXPOSE](https://docs.docker.jp/engine/reference/builder.html#expose)         | コンテナの実行時、指定した ネットワーク・ポートをコンテナがリッスンするように、Docker へ通知するのが `EXPOSE` 命令です。                                        |
| [VOLUME](https://docs.docker.jp/engine/reference/builder.html#volume)         | 指定した名前で マウントポイントを作成します。                                                                                      |
| [ARG](https://docs.docker.jp/engine/reference/builder.html#arg)               | 構築時(build-time) にユーザが渡せる変数を定義します。変数を渡すには、構築時に `docker build` コマンドで `--build-arg <変数名>=<値>` を指定します。           |
| [SHELL](https://docs.docker.jp/engine/reference/builder.html#shell)           | _シェル_ 形式で使われるデフォルトのコマンドを上書きできます。                                                                             |

[^l]: コンテナイメージを構成する **「変更差分の積み木（読み取り専用のスナップショット）」** のことです。`Dockerfile` の命令（`FROM`、`RUN`、`COPY` など）を上から順に実行するたび、1つのレイヤが作られ、それらが重なって1つのイメージになります。

