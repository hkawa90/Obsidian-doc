### Dockerでイメージ名とタグ名を変更する方法
- [【Docker】イメージ名とタグ名を変更する方法 | エンジニアの眠れない夜](https://sleepless-se.net/2019/04/14/change-docker-image-and-tag-name/)
まずは`docker images`でイメージのIDを確認します。

イメージIDを確認したらこちらを置き換えるだけです。

`dokcer tag IMAGE_ID IMAGE_NAME:TAG`

例えば変更したい  
・イメージID：`c52af594ab69`  
・イメージ名：`test_image`  
・タグ名：`test`  
だった場合は下記のように書き換えればOKです。

`docker tag c52af594ab69 test_image:test`

試しに`docker images`で確認すると同じ`c52af594ab69`というIDでイメージ名とタグ名が`test_image`、`test`になっていることが確認できます。

![Dockerのイメージ名とタグ名を変更する方法](https://sleepless-se.net/wp-content/uploads/2019/04/Screen-Shot-2019-04-14-at-9.44.50-AM.png)