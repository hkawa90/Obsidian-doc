---
name: value
---
## CLI
Dart言語単体でCLIプログラムが作成できます。次のコマンドを実行することでテンプレートのプロジェクトが作成されて、サンプルコードが作成されます。

```bash
kawa90@NucBox-EVO-X2:~$ mkdir dart_example
kawa90@NucBox-EVO-X2:~$ cd !*
kawa90@NucBox-EVO-X2:~/dart_example$ dart create --help
Create a new Dart project.

Usage: dart create [arguments] <directory>
-h, --help                       Print this usage information.
-t, --template                   The project template to use.

          [cli]                  A command-line application with basic argument parsing.
          [console] (default)    A command-line application.
          [package]              A package containing shared Dart libraries.
          [server-shelf]         A server app using package:shelf.
          [web]                  A web app that uses only core Dart libraries.

    --[no-]pub                   Whether to run 'pub get' after the project has been created.
                                 (defaults to on)
    --force                      Force project generation, even if the target directory already exists.

Run "dart help" to see global options.
kawa90@NucBox-EVO-X2:~/dart_example$ dart create -t cli ex1
Creating ex1 using template cli...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/ex1.dart

Running pub get... 
  Resolving dependencies...
  Downloading packages...
  Changed 49 dependencies!

Created project ex1 in ex1! In order to get started, run the following commands:

  cd ex1
  dart run bin/ex1.dart
```
ディレクトリ構成は以下の通り。
```text
.
└── ex1
    ├── CHANGELOG.md
    ├── README.md
    ├── analysis_options.yaml
    ├── bin
    │   └── ex1.dart
    ├── pubspec.lock
    └── pubspec.yaml
```
以下のコマンドでコンパイルされて`build`フォルダに実行ファイルが生成されます。
```bash
dart build cli --target bin/cli.dart
```

```dart
// import:他のライブラリ（組み込みライブラリ、外部パッケージ、自作ファイル）を現在のファイルに取り込むための構文
import 'package:args/args.dart';
// const:コンパイル時に値が確定する定数を宣言したり、不変（イミュータブル）な定数オブジェクトを作ったりするためのキーワード
const String version = '0.0.1';

// ArgParser : 公式の args パッケージ で提供されるコマンドライン引数パーサー
//           : https://pub.dev/packages/args
// buildParser: 関数。ここでは引数なしのArgParserを返す関数。
// ..: カスケード記法（Cascade notation）です。同じオブジェクトに対して、プロパティの設定やメソッドの呼び出しを続けて書くときに使う
// 通常の書き方
// List<String> list = ['a'];
// list.add('b');
// list.add('c');
// 
// カスケード記法（..）を使った書き方
// List<String> list2 = ['a']
//   ..add('b')
//   ..add('c');

ArgParser buildParser() {
  return ArgParser()
    ..addFlag(
      'help',
      abbr: 'h',
      negatable: false,
      help: 'Print this usage information.',
    )
    ..addFlag(
      'verbose',
      abbr: 'v',
      negatable: false,
      help: 'Show additional command output.',
    )
    ..addFlag('version', negatable: false, help: 'Print the tool version.');
}
// void: 関数やメソッドが戻り値を返さない（使わない）
void printUsage(ArgParser argParser) {
  print('Usage: dart ex1.dart <flags> [arguments]');
  print(argParser.usage);
}

// main: いわゆるメイン関数で、実行が最初に始まるエントリーポイント
void main(List<String> arguments) {
  // final: プログラムを実行して値が代入されたあと変更できない
  final ArgParser argParser = buildParser();
  
  try {
    final ArgResults results = argParser.parse(arguments);
    // bool:  真偽値（true / false）だけを入れることができる型
    bool verbose = false;

    // Process the parsed arguments.
    if (results.flag('help')) {
      printUsage(argParser);
      return;
    }
    if (results.flag('version')) {
      print('ex1 version: $version');
      return;
    }
    if (results.flag('verbose')) {
      verbose = true;
    }

    // Act on the arguments provided.
    print('Positional arguments: ${results.rest}');
    if (verbose) {
      print('[VERBOSE] All arguments: ${results.arguments}');
    }
  } on FormatException catch (e) {
    // Print usage information if an invalid argument was provided.
    print(e.message);
    print('');
    printUsage(argParser);
  }
}
```

> [!note] 
> 0 始まりのインデックスで要素を管理する順序付きコレクション（他言語の配列に相当）で、Iterable を実装しています。
> ```
> // リテラル（通常は型推論で List<String> になる）
> final fruits = ['apple', 'banana', 'orange'];
> 
> // 型を明示・空リスト
> final emptyInts = <int>[];
> List<String> tags = [];
> 
> // 固定長リスト（要素数の変更・add/remove 不可）
> final fixed = List<int>.filled(3, 0); // [0, 0, 0]
> 
> // 生成関数（growable はデフォルト true）
> final squares = List.generate(4, (i) => i * i); // [0, 1, 4, 9]
> ```
> - [List class - dart:core library - Dart API](https://api.dart.dev/dart-core/List-class.html)

> [!note] try
> 例外が発生しそうなコードを囲み、on・catch・finally と組み合わせて安全にエラー処理を行うための構文
> ```dart
> try {
>   // 例外が起きるかもしれない処理
>   final value = int.parse('abc');
>   print(value);
> } on FormatException catch (e) {
>   // 特定の例外型だけを捕まえる
>   print('フォーマットエラー: $e');
> } catch (e, stackTrace) {
>   // それ以外の例外をすべて捕まえる（第2引数でStackTraceも取得可能）
>   print('その他のエラー: $e');
>   print(stackTrace);
> } finally {
>   // 例外の有無にかかわらず最後に必ず実行される処理（後処理など）
>   print('処理終了');
> }
> ```
> - ある例外をcatchして、それをまたthrowしたい場合は、rethrowが使えます。
> - [StackTrace class - dart:core library - Dart API](https://api.dart.dev/dart-core/StackTrace-class.html)
> - [Dartのfinallyとtry-catchの使い方｜例外処理（on・catch・rethrow）とFutureのwhenComplete | テックジム](https://techgym.jp/column/dart-error-handling/)

> [!note] print
> 引数に渡したオブジェクトを文字列に変換してコンソールや標準出力に表示
> - 変数は $変数名、計算や式は ${式} で文字列の中に埋め込めます。
> - そのまま print(obj) すると Instance of '...' と表示されるため、toString() をオーバーライドすると中身を見やすくできます。
> ログ管理やフィルタリングをしたい場合はdart:developer の log() を使うと名前やレベル、スタックトレースを付けて出力できます。
> ```dart
> void main() {
>   print('Hello, Dart!'); // 文字列の出力
> 
>   final name = 'Dart';
>   final count = 3;
>   print('言語: $name'); // 変数の埋め込み
>   print('合計: ${count + 2}'); // 式の埋め込み
> }
> ```

>[!Exceptions]
> いわゆる例外と言われるもので、実行時に起こりうる想定外の状況（通信失敗や不正な入力フォーマットなど）を表します。呼び出し側でハンドリングして復旧できるケースが中心です。
> [【Dart】Exception（例外）とError（間違い）の使い方](https://zenn.dev/iwaku/articles/2020-12-19-iwaku)
> -   [FormatException](https://api.dart.dev/stable/2.10.4/dart-core/FormatException-class.html)
> -   [IOException](https://api.dart.dev/stable/2.10.4/dart-io/IOException-class.html)
> -   [IsolateSpawnException](https://api.dart.dev/stable/2.10.4/dart-isolate/IsolateSpawnException-class.html)
> -   [TimeoutException](https://api.dart.dev/stable/2.10.4/dart-async/TimeoutException-class.html)
> ```dart
> throw FormatException("引数が渡されていません。");
> throw '例外が発生しました';
> ```

>[!Error]
>- [ArgumentError](https://api.dart.dev/dart-core/ArgumentError-class.html)
>- [AssertionError](https://api.dart.dev/dart-core/AssertionError-class.html)
>- [ConcurrentModificationError](https://api.dart.dev/dart-core/ConcurrentModificationError-class.html)
>- [Error](https://api.dart.dev/dart-core/Error-class.html)
>- [IndexError](https://api.dart.dev/dart-core/IndexError-class.html)
>- [NoSuchMethodError](https://api.dart.dev/dart-core/NoSuchMethodError-class.html)
>- [OutOfMemoryError](https://api.dart.dev/dart-core/OutOfMemoryError-class.html)
>- [ParallelWaitError](https://api.dart.dev/dart-async/ParallelWaitError-class.html)<V, E>
>- [RangeError](https://api.dart.dev/dart-core/RangeError-class.html)
>- [StackOverflowError](https://api.dart.dev/dart-core/StackOverflowError-class.html)
>- [StateError](https://api.dart.dev/dart-core/StateError-class.html)
>- [TypeError](https://api.dart.dev/dart-core/TypeError-class.html)
>- [UnimplementedError](https://api.dart.dev/dart-core/UnimplementedError-class.html)
>- [UnsupportedError](https://api.dart.dev/dart-core/UnsupportedError-class.html)

## 参考文献

[Dart tutorial](https://dart.dev/learn/tutorial)