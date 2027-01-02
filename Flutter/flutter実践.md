### Insatll
ここではLinuxのUbuntu系(実態はWSL2)を前提とします。Visual Studio Codeで拡張機能Flutterをインストールします。
このあとコマンドパレットで`Flutter:Run Flutter doctor`として、初回に出てくるFlutter SDKインストールを行います。

![[Pasted image 20261229192636.png]]
ここで、`Download SDK`をクリックして、
![[Pasted image 20261229192826.png]]
保管場所を適宜選んで数分待ちます。
`Flutter doctor`が実行されて、`Linux toolchain`が不足していると警告がでるので、適宜必要なパッケージをインストールする。
```shell
[✗] Linux toolchain - develop for Linux desktop
```

コマンドパレットで`Flutter:Create New Project`でFlutterのプロジェクトを作成できます。とりあえず、`Application A Flutter application with descriptive comments and tests`を選んでみます。このあとに、保存場所とプラットフォーム選択があります。プラットフォーム選択では、`android`, `ios`, `linux`, `macos`, `windows`, `web`を個別チェックできます。


> [!note] 
> libstdc++.soがないと怒られた。次のコマンドでいけた。`13`は適宜修正する。
> ```bash
> sudo apt install -y libstdc++-13-dev
> ```
> あとライブラリパスに下記を追加
> `/usr/lib/gcc/x86_64-linux-gnu/13`
> インクルードパスは下記を追加
> `/usr/include/c++/13`, `/usr/include/x86_64-linux-gnu/c++/13`
> これで行けるかと思ったがだめだった。
> ```bash
> echo "/usr/lib/gcc/x86_64-linux-gnu/13" >> /etc/ld.so.conf.d/x86_64-linux-gnu.conf
> ldconfig
> ```
> 最後の頼み
> ```bssh
> sudo ln -s /usr/lib/x86_64-linux-
> gnu/libstdc++.so.6 /usr/lib/x86_64-linux-gnu/libstdc++.so
> ```
> 上記ではインクルードファイルがないと怒られる。
> ```bash
>  fatal error: 'type_traits' file not found
> ```
> 上記は下記実行で一応実行できた。
> ```bash
> sudo apt install -y libstdc++-14-dev
> ```


1. `flutter doctor`
2.  `flutter pub get`
3.  pubspec.yamlをupdate

```bash
flutter create my_app
cd my_app
flutter run
```

