
```dart
var name = 'Bob';
Object name = 'Bob';
String name = 'Bob';
String? name  // Nullable type. Can be `null` or string.
String name   // Non-nullable type. Cannot be `null` but can be string.

int? lineCount; 
assert(lineCount == null);

late String description;

void main() {
  description = 'Feijoada!';
  print(description);
}

final name = 'Bob'; // Without a type annotation
final String nickname = 'Bobby';

const bar = 1000000; // Unit of pressure (dynes/cm2)
const double atm = 1.01325 * bar; // Standard atmosphere

```

#### late
`late`修飾子には2つの使用例があります。

- 宣言後に初期化される、nullを許容しない変数を宣言する。
- 変数を遅延初期化する。

Dartの制御フロー解析は、多くの場合、null許容でない変数が使用される前にnull以外の値に設定されているかどうかを検出できますが、解析が失敗することもあります。よくある例として、トップレベル変数とインスタンス変数が挙げられます。Dartはこれらの変数が設定されているかどうかを判断できない場合が多く、そのため判断を試みません。

変数が使用される前に設定されていると確信しているのに、Dart がそれに同意しない場合は、変数を次のようにマークすることでエラーを修正できます

####  ワイルドカード変数
ワイルドカード変数は、`_`非拘束のローカル変数またはパラメーターを宣言します。つまり、プレースホルダーです。初期化子が存在する場合は実行されますが、値にはアクセスできません。`_`同じ名前空間内に、同じ名前の宣言が複数存在しても、衝突エラーは発生しません。

ライブラリのプライバシーに影響を与える可能性のあるトップレベルの宣言やメンバーでは、ワイルドカード変数は使用できません。ブロックスコープ内での宣言（以下の例など）では、ワイルドカードを宣言できます。

- ローカル変数の宣言
    ```dart
    main() {
      var _ = 1;
      int _ = 2;
    }
    ```
    
- forループの変数宣言。
    ```dart
    for (var _ in list) {}
    ```
    
- キャッチ句のパラメータ
    ```dart
    try {
      throw '!';
    } catch (_) {
      print('oops');
    }
    ```
    
- 汎用型および関数型パラメータ。
    ```dart
    class T<_> {}
    void genericFunction<_>() {}
    
    takeGenericCallback(<_>() => true);
    ```
    
- 関数パラメータ
    ```dart
    Foo(_, this._, super._, void _()) {}
    
    list.where((_) => true);
    
    void f(void g(int _, bool _)) {}
    
    typedef T = void Function(String _, String _);
    ```
### 参考
- [Variables](https://dart.dev/language/variables)