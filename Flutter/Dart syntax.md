#### Arrow syntax
Dartのコードで「=>」という記号を見かけたことがあるかもしれません。この矢印構文は、右側の式を実行し、その値を返す関数を定義するためのものです。
```dart
bool hasEmpty = aListOfStrings.any((s) => s.isEmpty);
```

#### Cascades
同じオブジェクトに対して一連の操作を実行するには、カスケード（..）を使用します。次のような式を目にしたことがあるでしょう：
```dart
myObject.someMethod()
```
上記はsomeMethodの戻り値となるが、
```dart
myObject..someMethod()
```
カスケードとすると、myObjectが戻ることで、連続して、`myObject`を呼び出すことができるようになる。

