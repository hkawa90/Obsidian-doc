
### オペレータ一覧
| Description              | Operator                                                                                             | Associativity |
| ------------------------ | ---------------------------------------------------------------------------------------------------- | ------------- |
| unary postfix            | _`expr`_ `++`    _`expr`_ `--`    `()`    `[]`    `?[]`    `.`    `?.`    `!`                        | None          |
| unary prefix             | `-` _`expr`_    `!` _`expr`_    `~` _`expr`_    `++` _`expr`_    `--` _`expr`_      `await` _`expr`_ | None          |
| multiplicative           | `*`    `/`    `%`  `~/`                                                                              | Left          |
| additive                 | `+`    `-`                                                                                           | Left          |
| shift                    | `<<`    `>>`    `>>>`                                                                                | Left          |
| bitwise AND              | `&`                                                                                                  | Left          |
| bitwise XOR              | `^`                                                                                                  | Left          |
| bitwise OR               | `\|`                                                                                                 | Left          |
| relational and type test | `>=`    `>`    `<=`    `<`    `as`    `is`    `is!`                                                  | None          |
| equality                 | `==`    `!=`                                                                                         | None          |
| logical AND              | `&&`                                                                                                 | Left          |
| logical OR               | `\|`                                                                                                 | Left          |
| if-null                  | `??`                                                                                                 | Left          |
| conditional              | _`expr1`_    `?`    _`expr2`_    `:`    _`expr3`_                                                    | Right         |
| cascade                  | `..`    `?..`                                                                                        | Left          |
| assignment               | `=`    `*=`    `/=`    `+=`    `-=`    `&=`    `^=`    _etc._                                        | Right         |
| spread                   | `...`    `...?`                                                                                      | None          |
####  Arithmetic operators
|オペレーター|意味|
|---|---|
|`+`|追加|
|`-`|引き算|
|`-`_`expr`_|一項マイナス、別名否定(表現の符号を逆にする)とも呼ばれる|
|`*`|乗算|
|`/`|分断する|
|`~/`|Divide(整数結果を返す)|
|`%`|整数除算の残り(モジュロ)を求める|

| オペレーター      | 意味                                         |
| ----------- | ------------------------------------------ |
| `++`_`var`_ | _`ここで`__`(`_ 式値は_`var`_です)`=``+ 1` `+ 1` ) |
| _`var`_`++` | _`ここで`__`(`_ 式値は_`var`_です)`=``+ 1` )       |
| `--`_`var`_ | _`ここで`__`(`_ 式値は_`var`_です)`=``- 1` `- 1` ) |
| _`var`_`--` | _`ここで`__`(`_ 式値は_`var`_です)                 |

|オペレーター|意味|
|---|---|
|`==`|対等;以下の議論を参照|
|`!=`|等しくはない|
|`>`|より大きい|
|`<`|以下|
|`>=`|以下以上|
|`<=`|以下|

|オペレーター|意味|
|---|---|
|`as`|タイプキャスト([ライブラリ接頭辞](https://dart.dev/language/libraries#specifying-a-library-prefix)を指定する場合にも使用) )|
|`is`|オブジェクトが指定されたタイプの場合は True|
|`is!`|オブジェクトに指定されたタイプがない場合は True|

####  Logical operators

|オペレーター|意味|
|---|---|
|`!`_`expr`_|次の式を反転します(falseをtrueに、その逆も同様)|
|`\|`|論理的または|
|`&&`|論理的および|

#### Conditional expressions

Dartには、式を簡潔に評価できる2つの演算子があります それ以外の場合、[if-else](https://dart.dev/language/branches#if) 文を必要とする場合もあります:

_`条件 expr1`_ _`expr2`_`?``:`

_条件_が真の場合、_expr1_ を評価し(その値を返します); そうでなければ、_expr2_ の値を評価して返します。

_`EXPR1`_ _`EXPR2`_`??`

_expr1_が非nullの場合、その値を返します。 そうでなければ、_expr2_ の値を評価して返します。

値を割り当てる必要がある場合 ブール式に基づくと、 条件付き演算子 と を用いることを考えてみましょう。

#### Other operators

| オペレーター | 名称            | 意味                                                                                                                     |
| ------ | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `()`   | 関数の応用         | 関数呼び出しを表します                                                                                                            |
| `[]`   | 下付き文字アクセス     | 上書き可能なオペレーターへのコールを表します。例: int を渡してインデックスで要素にアクセスする`[]``fooList[1]``1``fooList``1`                                      |
| `?[]`  | 条件付き下付き付きアクセス | 同様に、最も左のオペランドはゼロになり得ます。例:int を渡して、インデックス上の要素にアクセスする(null の場合、式は null に評価されます)`[]``fooList?[1]``1``fooList``1``fooList` |
| `.`    | メンバーアクセス      | 式の性質を指します。例: 式から Selects プロパティ`foo.bar``bar``foo`                                                                      |
| `?.`   | 条件付きメンバーアクセス  | 同様に、最も左のオペランドはゼロになり得ます。例: SelectプロパティはNULLでない限り(その場合は の値がnullです)`.``foo?.bar``bar``foo``foo``foo?.bar`                 |
| `!`    | 非ゼロアサーション演算子  | 式をその基礎となる非null型にキャストし、キャストが失敗した場合はランタイム例外をスローします。例: asserts は null ではなく、プロパティ を選択します。ただし null の場合は実行時例外がスローされます。       |
#### Bitwise and shift operators

|オペレーター|意味|
|---|---|
|`&`|および|
|`\|`|または|
|`^`|XOR|
|`~`_`expr`_|一進ビット補数(0 は 1 になり、1 は 0)|
|`<<`|左にシフトする|
|`>>`|右にシフトする|
|`>>>`|符号なし 右シフト|
#### Spread operators

### null-coalescing operator (??)

### null check operator(!)

! はNullアサーション演算子で、「この値は null ではないはずだから、非Null型として扱って」とコンパイラに伝える記号です。

#### Null許容型の引数を非Nullとして扱うdart
```dart
void printLength(String? text) {
  // textがnullでないことを保証して .length にアクセスする
  print(text!.length);
}
```
#### 呼び出し側で ! をつける場合
String を受け取る関数に String? を渡すときなどに使います。
```dart
void greet(String name) {
  print('Hello, $name');
}

void main() {
  String? userName = 'Taro';
  greet(userName!);
}
```

#### Null-aware operators
Dart には、null である可能性のある値を扱うための便利な演算子がいくつか用意されています。その一つが `??=` という代入演算子で、これは変数が現在 `null` の場合にのみ、その変数に値を代入します：
```dart
int? a; // = null
a ??= 3;
print(a); // <-- Prints 3.

a ??= 5;
print(a); // <-- Still prints 3.
```

#### `$` operator
どちらも単純な値である。 そしてDartの文字列補間は処理します。 それらを文字列表現に変換します。 オペレーターを使うだけで、 それらをシングルクォートで囲み、その間にスペースを入れてください:
```dart
String stringify(int x, int y) {
  return '$x $y';
}
```

#### conditional member access operator (`?.`)

#### 注意点

- 実際の値が null だった場合、コンパイルは通っても実行時に例外（Null check operator used on a null value）が発生してクラッシュします。
- null になり得る場合は、 ! よりも ??（デフォルト値の指定）や ?.（安全なアクセス）、if (x != null) でのチェックを使う方が安全です。


### 参考文献

- [Operators](https://dart.dev/language/operators)