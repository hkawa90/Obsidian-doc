## **DartPadはブラウザ上でDartやFlutterのコードを手軽に書いて実行できるオンラインツールです。**

## DartPadの基本概要

DartPadは**WebブラウザだけでDartプログラムを記述・実行できるサービス**で、開発環境のインストールは不要です。入力したコードは即座に実行され、右側の画面に結果が表示されます。これにより、Dartの学習や簡単なプロトタイピングがすぐに行えます 

## 基本操作

1. **アクセス**: DartPad公式サイト（ https://dartpad.dev/ ）にブラウザでアクセスします 
2. **コード入力**: 左側のエディタにDartコードを入力します。初期状態でサンプルコードが表示されている場合もあります 
3. **実行**: 画面上部の青い「Run」ボタンをクリックすると、右側に実行結果が表示されます 
4. **サンプル利用**: 「Samples」からサンプルコードを選んで実行することも可能です。FlutterアプリのUIサンプルも試せます 

## Flutter対応

DartPadは**Flutterコードもサポート**しており、UIを含むアプリケーションをブラウザ上で試すことができます。Flutterモードに切り替えると、右側の出力が「UI Output」となり、ボタン操作やカウンターなどの動作を確認できます

## コード共有

作成したコードは**URLを生成して共有**可能です。チームメンバーや他の開発者と簡単にコードを共有し、フィードバックを得ることができます 

## 注意点

- DartPadでは**dart:ioや外部パッケージ（firebase_coreやsqfliteなど）は使用できません** 
- ファイル操作や高度なプロジェクト構成の学習には制限がありますが、学習や簡単な検証には十分です

### 埋め込み

[Link or embed](https://github.com/dart-lang/dart-pad#link-or-embed)を参考に埋め込みを`iframe`で実行例を下記に示します。

<iframe
  src="https://dartpad.dev/?sample=counter&amp;embed=true&amp;theme=light"
  title="Flutter counter example"
  width="100%"
  height="600"
  style="border: 0"
></iframe>

実際のやり方は[DartPadにソースコードを動的に埋め込む #Flutter - Qiita](https://qiita.com/umatoma/items/1963de019fabffad6019)が詳しいです。
