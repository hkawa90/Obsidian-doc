
FlutterにおけるDartの位置づけ
「UIを描画するフレームワーク（Flutter）と、ネイティブ／Webの各ターゲットをつなぐ言語です。

概要
クロスプラットフォームかつWeb対応やCLIツール・サーバーサイドで実行できます。言語として特徴は​型推論を備えた静的型付け、非同期処理とエコシステム、Null安全性、高い生産性と実行性能の両立です。

​主な特徴
​高い生産性と実行性能の両立（JIT / AOT）
開発中は JIT（Just-In-Time）コンパイル により変更を素早く反映でき（Flutterのホットリロードなど）、本番配布時は AOT（Ahead-Of-Time）コンパイル でネイティブ機械語へ変換して高速起動・高パフォーマンスを実現します。  
​サウンドなNull安全性（Sound Null Safety）
Dart 3以降で標準化された仕組みにより、原則として null になり得る型を明示する必要があり、実行時の予期せぬクラッシュを減らせます。  
​型推論を備えた静的型付け
JavaやC#、JavaScriptに近いCスタイルの構文を持ちつつ、型推論によって記述量を抑えながら大規模開発でも保守しやすくなっています。  
​非同期処理とエコシステム
Future / Stream と async / await で非同期処理を扱いやすく、公式パッケージリポジトリ pub.dev から各種ライブラリを導入できます。


相互運用

主な仕組み・ツール 典型的な用途
C / 共有ライブラリ dart:ffi / ffigen WindowsのDLL、Linuxの .so、macOSの .dylib、C/Rust製コアの呼び出し
JavaScript / ブラウザ dart:js_interop / package:web Web API、既存JSライブラリの利用（Wasm対応の現行ルート）
Java / Kotlin JNI系 / jnigen Android SDKやJVM系ライブラリのバインディング連携
Objective-C / Swift ffigen（Obj-C連携）等 Apple系フレームワーク連携（FlutterのUI/アプリ境界ではPlatform ChannelsやPigeonも定番）

### 参考
- [Dartプログラミング言語](https://dart.dev/)
- [Dart cheatsheet](https://dart.dev/resources/dart-cheatsheet)