ウィジェットからUIを構築、ウィジェットは一言でいうと「UIを構成する部品（設計図・設定）」のことです。ボタンや文字のような見た目の要素だけでなく、余白、配置（レイアウト）、アニメーション、テーマ設定、さらにはアプリ全体まで、ほぼすべてがWidgetとして表現されます。

Flutter は UI レイヤーを 2 つの階層に構成しています。スタイルに依存しないコアwidgetsライブラリ (Flutter SDK によって直接提供されます) と、pub.dev で入手可能な デザインシステムパッケージmaterial_uiおよび cupertino_uiです。

パッケージmaterial_ui​は「アプリやWebサイトの見た目を、今どきで統一感があり、ユーザーごとに馴染むデザインにするためのルールと部品のセット」です。[Material 3 for Flutter | The Flutter Blog](https://share.google/HGgWJixRbNv1my2cy)が参考になる。

一方cupertino_uiはAppleのiOSデザイン言語をFlutterアプリに実装するウィジェットのコレクションです。Cupertino design for Flutter https://share.google/iqNfwcto0lz5UcBb4
```dart
// Material
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(
    const Center(
      child: Text(
        'Hello, world!',
        textDirection: TextDirection.ltr,
        style: TextStyle(color: Colors.blue),
      ),
    ),
  );
}
```


Building user interfaces with Flutter
https://docs.flutter.dev/ui