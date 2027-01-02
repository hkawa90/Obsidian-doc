Dart のジェネリクス（Generics）は、**クラス・関数・型エイリアスなどに「型パラメータ（`<T>` など）」を持たせ、再利用性と型安全性を両立する仕組み**です。`List<int>` や `Map<String, dynamic>` のように日常的に使っているコレクションもジェネリクスで定義されています。

### 1. 基本：ジェネリッククラスと関数

```dart
// ジェネリッククラス
class Box<T> {
  Box(this.value);
  final T value;
}

// ジェネリック関数（型推論が効く）
T firstOrThrow<T>(List<T> items) {
  if (items.isEmpty) throw StateError('empty');
  return items.first;
}

void main() {
  final intBox = Box<int>(42);
  final name = firstOrThrow(['alice', 'bob']); // String と推論される
  print('${intBox.value}, $name');
}
```

### 2. 型制約（`extends`）

「どんな型でもよい」わけではなく、特定の基底クラス・インターフェース・ミックスインを満たす型だけに絞れます。

```dart
abstract class Identifiable {
  String get id;
}

String getId<T extends Identifiable>(T item) => item.id;
```

### 3. よく使うパターン

- **結果型（成功／失敗の表現）**
    
    ```dart
    sealed class Result<T> {
      const Result();
    }
    final class Ok<T> extends Result<T> {
      const Ok(this.value);
      final T value;
    }
    final class Err<T> extends Result<T> {
      const Err(this.message);
      final String message;
    }
    ```
    
- **型エイリアス（`typedef`）**
    
    ```dart
    typedef JsonMap = Map<String, Object?>;
    typedef Mapper<T, R> = R Function(T input);
    ```
    
- **コレクションの共変性（実行時チェックに注意）** Dart の `List<T>` は共変（`List<int>` を `List<num>` として扱える場合がある）なので、要素を追加するときに `CastError` / `TypeError` が起きることがあります。境界で型を変換したい場合は `.cast<T>()` や `List.from` の意図を確認してください。
    

### 4. 実務での注意点

- **実行時の型情報（Reified generics）:** Dart は実行時にもジェネリック型引数を保持します（`x is Box<int>` のような判定が可能）。ただし、`dynamic` が混ざると静的チェックをすり抜けて実行時エラーになることがあります。
    
- **`Object?` と `dynamic` の使い分け:** 任意の型を受けたいジェネリックの制約やマップ値では、安易な `dynamic` よりも `Object?` の方が安全です。
    
- **Dart CLI / ネイティブ連携との相性:** FFI や JS 相互運用（`dart:js_interop`）のラッパーを書くときは、外部境界を非ジェネリックまたは明示的な型に閉じ込めると、エラーメッセージが追いやすくなります。

### 参考

- [【Dart】Dart ジェネリクス（Generics）徹底解説 #Dart - Qiita](https://qiita.com/nozomi2025/items/9a328628919baf944b59)
- [【Dart】安全で効率的なコードを書くためのGenerics（総称型）基礎](https://zenn.dev/iwaku/articles/2020-12-21-iwaku)1