
#### dockerfile
Dockerfileはコンテナイメージの設計図です。

#### .dockerignore
DockerfileのCOPYコマンドでコピーしたくないファイルやディレクトリを指定するファイルのことです。

```.dockerignore
# コメント 
*/temp* 
*/*/temp* 
temp?
```

解説はDocker-docs-jaに[.dockerignore ファイル](https://docs.docker.jp/engine/reference/builder.html#dockerignore))記載があります。

### docker-compose.yml
複数コンテナの起動・管理設定です。
- [【Docker Compose】今更聞けない、docker-compose.ymlの書き方や仕組み #初心者向け - Qiita](https://qiita.com/shimada_slj/items/3580b0426fa6b73e4638)
- [docker-compose.yml の書き方完全ガイド【Docker Compose v2対応・MySQL・Redis・Nginx設定サンプル付き】【2026年版】 | GENDOSU@NET](https://gendosu.jp/archives/3024)
- [Compose file reference | Docker Docs](https://docs.docker.com/reference/compose-file/)