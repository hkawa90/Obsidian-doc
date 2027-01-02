1. プロジェクト用のフォルダを作成
2. Dockerfileを作成
   サンプル：
   ```docker
	FROM alpine:3.20
	WORKDIR /app
	COPY . .
	CMD ["sh", "-c", "echo hello"]
   ```
3. コンテナイメージ作成
   VSCodeでDockerファイルを右クリックして、`Build Image ...`を選択。
![[Pasted image 20270101100703.png]]

4. Dockerイメージの確認
   下記コマンド（VSCodeのターミナル内で）でコンテナイメージ一覧表示された中に先程のコンテナイメージがあるか確認する。
   ```shell
   docker image ls
   ```
5. 動作確認
   下記コマンド（VSCodeのターミナル内で）で実行できる。適宜オプションをつける。
   ```shell
   docker run <名前：タグ>
   ```

