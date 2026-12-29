1つのコードからiOSやAndroid、Web、Windows、macOS、Linux向けのUIアプリを作れる仕組みです。

主な特徴

• クロスプラットフォーム対応：同じソースコードをベースに複数環境へ展開でき、画面の見た目や挙動を揃えやすいです。
• Widgetで画面を構成：ボタンや文字、余白などの部品（Widget）を組み合わせてUIを作ります。
• ホットリロード：コードを変更した内容をアプリを再起動せずにすぐ画面へ反映でき、UIの調整が速く進みます。
• 高パフォーマンス：ネイティブコードへのコンパイルや独自の描画基盤（iOSやAndroidの多くの環境ではImpellerへの移行が進行、WebはSkiaなど）により滑らかな描画を狙えます。

よく使われる用途・事例

• モバイルアプリ：EC、予約、会員向け、学習アプリなど（iOS・Androidの共通化）
• Webアプリ：管理画面やダッシュボードなど操作中心の画面
• デスクトップアプリ：社内ツールや店舗端末向けアプリ

注意点・デメリット

• OS固有機能や最新対応：カメラや決済、OS独自のAPIはパッケージやネイティブ側の実装が必要になることがあります。
• WebのSEO・用途制限：検索流入が中心の記事メディアなどは、従来のWeb技術の方が向くケースがあります。
• 情報・人材面：深いトラブルシュートでは英語の公式ドキュメントを読む場面があり、Dartの知見を社内に残すかどうかも検討ポイントです。

一言でいうと、Dartは「プログラミング言語」、Flutterは「その言語で作られたUIフレームワーク（開発キット）」です。

​料理に例えるなら、**Dartが「日本語や包丁・コンロ」**、Flutterが「レシピ集と盛り付け用の器（iOS/Android/Web/デスクトップ向け）」にあたります。

### ​1. Dart の役割（言語・実行基盤）

​Googleが開発したプログラミング言語で、Flutterのアプリは基本的にDartで書きます。

- ​**変数・関数・非同期処理（****async****/****await****）・型安全**など、アプリ開発に必要な土台を担当。
- ​**コンパイルの使い分けができる**のが強みです。
    - ​開発中（JIT）：変更を素早く反映し、**Hot Reload**（画面を保ったままコードを反映）を支える。
    - ​本番ビルド（AOT）：ネイティブコードにコンパイルし、高速に動かす。

### ​2. Flutter の役割（UIフレームワーク・エンジン）

​1つのコードベースから、iOS / Android / Web / Windows / macOS / Linux などのアプリを作るための枠組みです。

- ​**Widget（ウィジェット）中心の設計：** ボタンや文字、余白まで「すべてWidget」として組み立てます。
- ​**自前の描画エンジン：** OS標準のUI部品をそのまま借りるのではなく、Flutter側の描画エンジンで画面を描くため、OS間で見た目を揃えやすいのが特徴です。

![[Pasted image 20261226192221.jpg]]

Genkit Dartを使えば、同じ生産性をフルスタックのエージェント型アプリにも適用できます。Announcing Genkit Dart 1.0: Build production-ready agentic apps with Dart and Flutter | The Flutter Blog https://share.google/TzbbsTnWnDPfrmxlA

[[開発環境]]

[Flutterの開発事例10選｜企業の導入メリット・注意点などを解説 - Sun* / サンアスタリスク](
https://sun-asterisk.com/service/development/topics/systemdev/5949/)

[Dart documentation](https://dart.dev/docs)
[Flutter documentation](https://docs.flutter.dev/)
Building user interfaces with Flutter
https://docs.flutter.dev/ui