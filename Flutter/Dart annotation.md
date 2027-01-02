### アノテーション
メタデータを使用してコードに関する追加の静的情報を提供します。

#### 組み込み
##### [`@Deprecated`](https://api.dart.dev/dart-core/Deprecated-class.html)
アノテーション `@Deprecated('migration')` は、機能を非推奨としてマークします。
この `@Deprecated` アノテーションは、移行手順を指定せずに、未指定の「次のリリース」まで非推奨とすることを示す省略形です。
機能とは、ライブラリ全体から単一のパラメータに至るまで、APIのあらゆる部分を指します。
`@Deprecated`アノテーションの目的は、現在その機能を使用している開発者に対し、たとえその機能が現時点で正常に動作していても、近いうちにコード内での使用を中止する必要があることを知らせることです。

```dart
class Calculator {
  @Deprecated('use add instead')
  void oldAdd(int a, int b) {
    print(a + b);
  }
  void add(int a, int b) => print(a + b);
}

void main() {
  Calculator().add(2, 3);
}
```
##### [`@deprecated`](https://api.dart.dev/dart-core/Deprecated-class.html)

##### [`@override`](https://api.dart.dev/dart-core/override-constant.html)
インターフェースのメンバーをオーバーライドするインスタンスメンバーに対するアノテーション。
アノテーションは、Dart プログラムの意味には何の影響も与えません。このアノテーションは Dart アナライザによって認識され、それによってアナライザは、それ自体は有効なプログラムであっても、潜在的な問題についてヒントや警告を提供できるようになります。したがって、このアノテーションの意味は Dart アナライザによって定義されます。
##### [`@pragma`](https://api.dart.dev/dart-core/pragma-class.html)
Dart プログラムを扱うツールは、宣言に対するプラグマ注釈として、その動作を指示するヒントを受け入れることがあります。各ツールは、どのヒントを受け入れるか、その意味は何か、そして注釈が付けられたエンティティのサブパーツに適用されるかどうかや適用方法を決定します。
プラグマ・ヒントを認識するツールは、そのツールを識別するためのプラグマ接頭辞を指定する必要があります。また、その接頭辞で始まり、その後に「:」が続く名前のヒントについては、そのツール向けのヒントであるかのように認識する必要があります。他のツールの接頭辞を持つヒントは、そのツールとの互換性が目的でない限り、無視されるべきです。

#### アナライザーサポート

##### [`@visibleForTesting`](https://pub.dev/documentation/meta/latest/meta/visibleForTesting-constant.html)
テストでのみ使用すべきパブリック宣言に対するアノテーション。
テストのためだけにパブリックにされた宣言にアノテーションを付けるために使用されます。
この宣言は利用可能なものとして扱ってはならず、テスト以外では使用してはなりません。また、明示的に許可されていない限り、宣言が行われたパッケージの外では使用してはなりません。
このアノテーションは、本来パブリックに利用可能な宣言、つまりパッケージの lib/ フォルダ内にあるアクセス可能な宣言に対してのみ使用することを意図しています。
##### [`@awaitNotRequired`](https://pub.dev/documentation/meta/latest/meta/awaitNotRequired-constant.html)
Future を無視できる非同期関数に対するアノテーション。
Future を返す関数（コンストラクタ、ゲッター、メソッド、演算子を含む）や、Future 型の変数宣言（トップレベル変数、インスタンス変数、静的変数を含む）にアノテーションを付けるために使用されます。Futurevalue を await する必要がないことを示します。これは、その Future がエラーで完了することはないこと、また、完了時に返される値について、何らかの方法で破棄や処理を行う必要がないことを意味します。
アノテーションが付けられたメンバーをオーバーライドするインスタンスメンバーも、この契約に従うことが期待されます。
#### カスタム
独自のメタデータ注釈を定義できます。以下はその例です。 2つの引数を持つ注釈の定義:`@Todo`

```dart
class Todo {
  final String who;
  final String what;

  const Todo(this.who, this.what);
}
```

そして、その注釈を使う例をご紹介します:`@Todo`

```dart
@Todo('Dash', 'Implement this function')
void doSomething() {
  print('Do something');
}
```

#### ターゲット指定

##### [`@Target`](https://pub.dev/documentation/meta/latest/meta_meta/Target-class.html)

### 参考

- [Dart metaパッケージアノテーション完全ガイド](https://zenn.dev/narun/articles/20251104-dart-meta-annotations-guide)
- [Dartアノテーション完全ガイド！初心者でもわかる7つのステップ – Japanシーモア](https://jp-seemore.com/app/16872/)