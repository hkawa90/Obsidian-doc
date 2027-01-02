
#### 同期処理[^非同期処理]
次の例は、同期処理で、順次命令が実行されます。
```dart
// This example shows how *not* to write asynchronous Dart code.
import 'dart:io';

String createOrderMessage() {
  var order = fetchUserOrder();
  return 'Your order is: $order';
}

String fetchUserOrder() {
  // Imagine that this function is more complex and slow.
  for (var i = 0; i < 100000; i++) {
    print(" ");
  }
  return '*Small Latte';
}

void main() {
  DateTime now = DateTime.now();
  print("*" + now.toString());
  print(createOrderMessage());
  now = DateTime.now();
  print("*" + now.toString());
}
```

上記の結果は、fetchUserOrder()の出力を除くと、
```shell
*2026-12-31 12:03:13.152946
Your order is: *Small Latte
*2026-12-31 12:03:13.256961
```

```mermaid
flowchart LR 
A[main] --> B[createOrderMessage] --> C[fetchUserOrder] --> D[createOrderMessage] -->E[main]
```
#### 非同期処理[^非同期処理]
下記は非同期処理のfetchUserOrder()関数を呼び出すが、fetchUserOrder()関数は非同期処理としてメインスレッドとは別に動作するため、createOrderMessage()はfetchUserOrder()の完了を待たずに動作するため、結果として`order`を文字列として表示しようとするが、[Future](https://api.dart.dev/dart-async/Future-class.html)のインスタンスのまま表示してしまう。
```dart
// This example shows how *not* to write asynchronous Dart code.

String createOrderMessage() {
  var order = fetchUserOrder();
  return 'Your order is: $order';
}

Future<String> fetchUserOrder() =>
    // Imagine that this function is more complex and slow.
    Future.delayed(const Duration(seconds: 2), () => 'Large Latte');

void main() {
  print(createOrderMessage());
}
```
実行結果は以下の通り。
```shell
Your order is: Instance of '_Future<String>'
```

`async/await`を使って非同期処理の完了を待つ形にする。
```dart
Future<String> createOrderMessage() async {
  var order = await fetchUserOrder();
  return 'Your order is: $order';
}

Future<String> fetchUserOrder() =>
    // Imagine that this function is
    // more complex and slow.
    Future.delayed(const Duration(seconds: 2), () => 'Large Latte');

Future<void> main() async {
  print('Fetching user order...');
  print(await createOrderMessage());
}
```
実行結果は以下の通り。
```dart
Fetching user order...
Your order is: Large Latte
```

> [!note] Future
> Futureは、非同期処理の結果を管理するための重要なオブジェクトです。Futureは「将来得られる値」を表し、**async / await**キーワードと組み合わせることで、非同期処理を簡単に記述できます。

> [!note] FutureOr
> [FutureOr](https://api.dart.dev/dart-async/FutureOr-class.html)
> - [[Dart/Flutter] FutureOr型とは](https://zenn.dev/aomi/articles/eee95bfb5bb347)

> [!note] async
> 非同期処理を行う関数に指定するキーワード
> - [dart:async](https://dart.dev/libraries/dart-async#stream)

> [!note] await
> 非同期処理が完了するまで待機するキーワード

> [!note] await for
> 到着したイベントをストリームから読み取ります。ループが1回進むたびに、ストリームが発行した次の値を受け取ります。
> ```dart
> await for (final value in stream) {
>   print(value);
> }

> ```
### 参考
- [Asynchronous programming: futures, async, await](https://dart.dev/libraries/async/async-await)
- [【Dart】Futureクラスとasync/awaitの基本的な使い方](https://zenn.dev/iwaku/articles/2020-12-29-iwaku)

[^非同期処理]: 非同期処理とは、ある処理の完了を待たずに、別の処理を進める仕組みです。たとえば、WebページがAPIからデータを取得している間も、画面操作を止めずに済みます。
[^同期処理]: 処理Aを開始した後、完了を待たずに処理Bへ進む 。