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
1. `flutter doctor`
2.  `flutter pub get`
3.  pubspec.yamlをupdate

```bash
flutter create my_app
cd my_app
flutter run
```

