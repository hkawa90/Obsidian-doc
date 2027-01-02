
### tzdataインストールで質問が出てしまう

```dockerfile
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
  apt-get install -y --no-install-recommends tzdata
ENV TZ=Asia/Tokyo
```

### マルチステージ
- ステージ指定は`--target`
- ステージ名には小文字のみ

### 表示フォーマットオプション

```shell
--format "table {{.ID}}\t{{.Repository}}\t{{.Tag}}\t{{.CreatedSince}}\t{{.Size}}"
```
`\t`を`,`にすればCSV形式になる。

| Tableのフィールド名 | 表示されるフィールド名 | 
| ------------------- | ---------------------- |
| .Repository         | REPOSITORY             |
| .Tag                | TAG                    |
| .Digest             | DIGEST                 |
| .ID                 | IMAGE ID               |
| .CreatedSince       | CREATED                |
| .Size               | SIZE                   |

上記以外は、[docker/api/client/formatter/formatter.go at master · BrianBland/docker](https://github.com/BrianBland/docker/blob/master/api/client/formatter/formatter.go)を参照。

### ヒアドキュメント

[Introduction to heredocs in Dockerfiles | Docker](https://www.docker.com/blog/introduction-to-heredocs-in-dockerfiles/)のようにヒアドキュメントが使える。さらにヒアドキュメントを埋め込むこともできる。

```dockerfile title="heredocs in heredocs"
RUN <<EOF
cat  << _END_ >> /home/$user/.bashrc
export NVM_DIR="/home/$user/.nvm" 
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm 
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion 
_END_
EOF
```

### build時のshell

デフォルトでは`sh -c`となっているが、`SHELL`で変更可能。

```dockerfile
SHELL [ "/usr/bin/bash", "-c" ]
```

#### [【Docker】docker-compose.ymlで生成されるイメージ名、コンテナ名を自由に制御する | 株式会社シーポイントラボ](https://cpoint-lab.co.jp/article/202502/26930/)

### dockerでRUN時にホストのカレントとコンテナのカレントを合わせたい
`docker run` 時にホストのカレントディレクトリとコンテナ内のカレントディレクトリを合わせるには、**`-v`（バインドマウント）** と **`-w`（ワークディレクトリ指定）** を組み合わせて、**同じパス**を指定します。
  
Bash

```shell
docker run --rm -it -v "$PWD":"$PWD" -w "$PWD" <イメージ名> <コマンド>
```

#### ポイント

- **`-v "$PWD":"$PWD"`**：ホストの現在地（`$PWD`）をコンテナ内の同じパスにマウントします。
- **`-w "$PWD"`**：コンテナ起動後のカレントディレクトリ（`WORKDIR`）をそのパスに設定します。
- **`--rm`**：コマンド終了後にコンテナを自動削除します（ワンショット実行向け）。
    
#### よく使う応用形

#### 1. 権限（UID/GID）もホストに合わせる（Linux向け）

コンテナ内でファイルを生成したときにホスト側で `root` 所有になるのを防ぎたい場合は、`--user` を追加します。
  
Bash

```shell
docker run --rm -it \
  --user "$(id -u):$(id -g)" \
  -v "$PWD":"$PWD" \
  -w "$PWD" \
  <イメージ名> <コマンド>
```

#### 2. シェル関数／エイリアスにして使い回す（`~/.bashrc` や `~/.zshrc`）

毎回長く打つのが面倒な場合は関数化しておくと便利です。
Bash

```shell
drun() {
  docker run --rm -it -v "$PWD":"$PWD" -w "$PWD" "$@"
}
# 使い方: drun ubuntu pwd
```

#### 3. Windows（PowerShell / Git Bash）での注意点

- **Git Bash**: `"$PWD"` のまま動くことが多いですが、パス変換が効かない場合は `"$(pwd -W)"` の利用を検討してください。
    
- **PowerShell**: `${PWD}` を使うとカレントパスを参照できます（例: `-v "${PWD}:${PWD}" -w "${PWD}"`）。ただし Docker Desktop のファイル共有対象ドライブである必要があります。
    

#### よくあるハマりどころ

- **コンテナ側に親ディレクトリが存在しない／書き込み権限がない**：例えホストが `/Users/alice/work` でも、イメージ側で作成できないパスや読み取り専用だと失敗します。その場合は `-v "$PWD":/work -w /work` のように固定マウント先に逃がすのが確実です。
    
- **Docker Compose を使っている場合**：`docker compose run` では `-v` / `working_dir` の指定がサービス定義に依存するため、都度合わせるなら上記の `docker run` か、`volumes` / `working_dir` を合わせる運用になります。

###  Dockerで「I have no name!」エラーを解決する方法

dockerコンテナ内で「I have no name!」と表示されるのは、ホストのユーザーID（UID）やグループID（GID）がコンテナ内で対応する名前を持たないためです。この問題は、特に_-u $(id -u):$(id -g)_オプションを使用してコンテナを起動した場合に発生します。

例
```bash
$ docker run --rm -it -u $(id -u):$(id -g) ubuntu bash
I have no name!@container_id:/#
```

この状態では、ユーザー名が表示されず、_sudo_などのコマンドも使用できません。

解決方法

1. ホストのユーザー情報をコンテナにマウントする

ホストの_/etc/passwd_や_/etc/group_ファイルをコンテナにマウントすることで、UIDやGIDに対応する名前を認識させることができます。

**コマンド例:**
```bash
docker run --rm -it \
-u $(id -u):$(id -g) \
-v /etc/passwd:/etc/passwd:ro \
-v /etc/group:/etc/group:ro \
ubuntu bash
```
これにより、_I have no name!_ではなく正しいユーザー名が表示されます。

2. Dockerfileでユーザーを作成する

カスタムDockerイメージを作成し、指定したUIDとGIDでユーザーを追加します。

**Dockerfile例:**
```dockerfile
FROM ubuntu:latest
  
# ユーザーとグループを作成
RUN groupadd -g 1000 mygroup && \
useradd -m -u 1000 -g mygroup myuser
  
# デフォルトユーザーを設定
USER myuser
```


**ビルドと実行:**
```bash
docker build -t custom_ubuntu
docker run --rm -it custom_ubuntu bash
```

3. sudoを有効化する（必要な場合）

コンテナ内で_sudo_を使用したい場合は、以下のように設定します。

**Dockerfile例:**
```dockerfile
FROM ubuntu:latest
RUN apt-get update && apt-get install -y sudo && \
groupadd -g 1000 mygroup && \
useradd -m -u 1000 -g mygroup myuser && \
echo "myuser ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/myuser
  
USER myuser
```
これらの方法で、「I have no name!」問題を解決し、快適にDockerコンテナを利用できます。

### Dockerイメージ内に **Linux版デスクトップ `code`（`apt` の `code` パッケージ等）** をインストールし、それを WSL2 上のコンテナで実行しよとすると、To use Visual Studio Code with the Windows Subsystem for Linux, please install Visual Studio Code in Windows and uninstall the Linux version in WSL. You can then use the `code` command in a WSL terminal just as you would in a normal command prompt.のメッセージが出て動かない

Linux版 `code` の起動スクリプトは、`WSL_DISTRO_NAME` などの環境変数や `/proc/sys/fs/binfmt_misc` / WSL特有の判定を見て **「WSL環境内でLinux版VS Codeが直接叩かれた」** と誤認（または検出）し、安全装置としてそのメッセージを出して終了します。

#### 目的別の対処法（3パターン）

##### 1. コンテナの中でGUIのVS Codeを起動したい場合（強引に回避）

起動時に **`DONT_PROMPT_WSL_INSTALL=1`** を渡すと、このチェックをスキップしてLinux版 `code` が起動を試みます。

Bash

```shell
DONT_PROMPT_WSL_INSTALL=1 code
```

※ Docker Compose なら `environment:` に以下を追加します。

```yaml
environment:
  - DONT_PROMPT_WSL_INSTALL=1
```

ただし、前述の通りコンテナ内でデスクトップ版 `code` を動かすには X11 / WSLg のソケットマウントや `--no-sandbox` などの追加設定が必要になりやすく、不安定になりがちです。

##### 2. ブラウザからVS Codeを使いたい場合（おすすめ）

イメージに入れるのをデスクトップ版 `code` ではなく **`code-server`** に切り替えます。WSL判定のメッセージは一切出ず、ポートフォワードすればWindows側のブラウザから快適に使えます。

##### 3. Windows側のVS Codeからコンテナ内を編集したい場合（一番王道）

Dockerイメージに **`code` は一切入れず**、Windows 11側にインストールしたVS Codeから **Dev Containers 拡張機能**（または Remote - SSH / Docker拡張機能）でコンテナにアタッチします。これが最も軽く、安定して動作します。

### Windows 11側にインストールしたVS Codeから **Dev Containers 拡張機能**（または Remote - SSH / Docker拡張機能）でコンテナにアタッチ

Windows 11のVS Codeから、WSL2上で動いているDockerコンテナにアタッチする手順は、**「Dev Containers」拡張機能を使う方法が一番シンプルで安定**しています。コンテナ内に `code` をインストールする必要はありません。
  
**1.VS Codeに拡張機能をインストールする:**1〜2分。
Windows 11側のVS Codeを開き、左の拡張機能アイコン（`Ctrl + Shift + X`）から以下を検索してインストールします。
  
- **WSL**（`ms-vscode-remote.remote-wsl`）
- **Dev Containers**（`ms-vscode-remote.remote-containers`）
- **Docker**（`ms-azuretools.vscode-docker` / 任意ですが一覧表示が便利です）

_Verification:_ 拡張機能タブの「インストール済み」に上記が表示され、ウィンドウ左下に青いアイコン（`><`）が表示されている。

**2.対象コンテナをWSL2上で起動しておく:**30秒。
WSL2のターミナルで対象コンテナが `Up` 状態になっていることを確認します。停止している場合は `docker start <コンテナ名>` または `docker compose up -d` で起動します。
  
_Verification:_ WSL2ターミナルで `docker ps` を実行し、接続したいコンテナが一覧に表示される。

**3.実行中のコンテナにアタッチする:**1分。
VS Codeで `F1`（または `Ctrl + Shift + P`）を押してコマンドパレットを開き、以下を実行します。

- **`Dev Containers: Attach to Running Container...`**
    
一覧から接続したいコンテナを選択すると、新しいVS Codeウィンドウが開き、自動でVS Code Serverがコンテナ内にセットアップされて接続されます。
  
_Verification:_ 新しいウィンドウの左下が `Container <イメージ名>`（またはコンテナ名）と表示され、左側のエクスプローラーでコンテナ内のファイルを開ける。

#### うまく一覧に出ない・Dockerが見つからない場合

Windows側のDocker Desktopを使わず **WSL2内に直接Docker Engineを入れている** 場合、Windows側のVS CodeからそのままではWSL2内のコンテナが見えないことがあります。その場合は次の手順で接続してください。
  

1. まずVS Codeの左下 `><` アイコン ＞ **`Connect to WSL`** でWSL2に接続する。
    
2. WSL2に接続した状態のVS Codeウィンドウで、改めて `F1` ＞ **`Dev Containers: Attach to Running Container...`** を実行する。
    

#### Docker拡張機能からGUIでつなぐ方法（おまけ）

左サイドバーに増えたクジラのアイコン（Docker）を開き、**CONTAINERS** ＞ 対象コンテナを右クリック ＞ **`Attach Visual Studio Code`** でも同じことができます。
  

#### 補足：Docker ComposeやDockerfileで毎回環境ごと開きたい場合

単発の「Attach」ではなく、プロジェクトフォルダを開いたときに自動でコンテナをビルド＆接続したい場合は、プロジェクトルートに `.devcontainer/devcontainer.json` を置いて **`Dev Containers: Reopen in Container`** を使う運用に切り替えられます。必要であればお使いの `compose.yaml` に合わせた最小構成も作れます。

### WSL2上のコンテナ内のgoogle-chromeを動かそうとすると下記エラーが出る。
```bash
google-chrome
[13:13:0102/132405.752474:ERROR:ui/ozone/platform/wayland/common/drm_render_node_path_finder.cc:41] drmGetDevices2() has not found any devices: No such file or directory (2)
Failed to move to new namespace: PID namespaces supported, Network namespace supported, but failed: errno = Operation not permitted
[13:13:0102/132405.794652:FATAL:content/browser/zygote_host/zygote_host_impl_linux.cc:243] Zygote process exited prematurely with exit code 82 (setuid sandbox: failed to move to new namespaces)
[0102/132405.801266:ERROR:third_party/crashpad/crashpad/util/file/file_io_posix.cc:146] open /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq: No such file or directory (2)
[0102/132405.801336:ERROR:third_party/crashpad/crashpad/util/file/file_io_posix.cc:146] open /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq: No such file or directory (2)
Trace/breakpoint trap      (core dumped) google-chrome
```

このエラーの決定打は以下の2行です。
```text
Failed to move to new namespace: PID namespaces supported, Network namespace supported, but failed: errno = Operation not permitted
FATAL: ... Zygote process exited prematurely with exit code 82 (setuid sandbox: failed to move to new namespaces)
```

#### 原因

Docker のデフォルトのセキュリティ制限（`seccomp` プロファイル）が、Chrome のサンドボックス起動に必要な **Linux の名前空間（namespace）作成をブロックしている**ためです。
  
なお、先頭の `drmGetDevices2()`（GPUレンダリングノードが見つからない）や末尾の `cpufreq` のエラーは、WSL2コンテナ環境ではよく出る**無害な警告**なので、クラッシュの直接原因ではありません。
#### 対処法（3パターン）

##### 1. とりあえず今すぐ起動確認する（最も手軽）
コンテナ内で `--no-sandbox`（必要に応じて GPU 回避の `--disable-gpu` も）を付けて実行します。
```shell
google-chrome --no-sandbox --disable-gpu
```

##### 2. Chrome のサンドボックスを有効にしたまま動かす（推奨）
ローカル検証であっても `--no-sandbox` を使わずに動かしたい場合は、`docker run` や `compose.yaml` 側で **seccomp 制限を緩和**してコンテナを起動します。
  
- **`docker run` の場合:**
    ```shell
    docker run --security-opt seccomp=unconfined --shm-size=2g ...
    ```
- **`compose.yaml` の場合:**
    ```compose.yaml
    services:
      app:
        security_opt:
          - seccomp:unconfined
        shm_size: '2gb'
    ```
    
※ さらに厳密にやる場合は、`unconfined` の代わりに Chromium 用のカスタム seccomp JSON を指定する方法もあります。

##### 3. 補足：画面が真っ暗／描画が重い場合

`drmGetDevices2()` の警告が出ている通り、コンテナ内に GPU デバイス（`/dev/dri` や WSLg の `/dev/dxg`）が渡っていないとソフトウェア描画になります。
もし起動後にウィンドウが真っ白・真っ黒になる場合は、以下も付けてみてください。
```shell
google-chrome --no-sandbox --disable-gpu --disable-dev-shm-usage
```
まずは **`google-chrome --no-sandbox --disable-gpu`** でウィンドウが立ち上がるか試してみてください。起動すれば、上記の `compose.yaml` 側に `security_opt` と `shm_size` を足して恒久対応するのが一番スムーズです。