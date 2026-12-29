
### Spread operators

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
#### 注意点

- 実際の値が null だった場合、コンパイルは通っても実行時に例外（Null check operator used on a null value）が発生してクラッシュします。
- null になり得る場合は、 ! よりも ??（デフォルト値の指定）や ?.（安全なアクセス）、if (x != null) でのチェックを使う方が安全です。


### 参考文献

- [Operators](https://dart.dev/language/operators)