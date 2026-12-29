## オプション引数

Dartのオプション引数には、オプションの位置引数（[ ]）とオプションの名前付き引数（{ }）の2種類があり、どちらも呼び出し時に引数を省略できます。

### オプションの位置引数（[ ]）

角括弧 [ ] で囲むと、順番通りに値を渡す省略可能な引数になります。必須引数の後ろに書きます。

```dart
void greet(String name, [String? greeting, int times = 1]) {
  final msg = greeting ?? 'こんにちは';
  for (var i = 0; i < times; i++) {
    print('$msg, $name!');
  }
}

void main() {
  greet('太郎'); // こんにちは, 太郎!（1回）
  greet('花子', 'おはよう'); // おはよう, 花子!（1回）
  greet('次郎', 'こんばんは', 2); // こんばんは, 次郎!（2回）
}
```

- デフォルト値を指定しない場合は null 許容型（String?）にする必要があります。
- = でデフォルト値を書けば、省略時にその値が使われます。
- 途中の引数だけを飛ばして後ろを指定することはできません。

### オプションの名前付き引数（{ }）

波括弧 { } で囲むと、呼び出し時に 引数名: 値 の形式で好きな順番で渡せます。
```dart
void createUser({required String name, int age = 20, String? bio}) {
  print('名前: $name, 年齢: $age, 自己紹介: $bio');
}

void main() {
  createUser(name: 'さくら');
  createUser(bio: 'Flutter好き', name: '健太', age: 25);
}
```

- 省略可能にしたい場合は、デフォルト値を設定するか、? をつけて null 許容型にします。
- 名前付き引数の中で必ず渡してほしいものには required をつけます。

### 使い分けの目安

- 引数が1〜2個で順番が自然なとき → オプションの位置引数（[ ]）
- 引数が複数ある、または意味を分かりやすくしたいとき → オプションの名前付き引数（{ }）

## 名前付き引数
Dartの名前付き引数は、関数やコンストラクタの引数を {} で囲んで定義し、呼び出し時に 名前: 値 の形式で指定できる仕組みです。順番を気にせず渡せるため、引数が多くなりがちなFlutterのWidgetやコンストラクタでよく使われます。⁠SIOS Tech Lab +3

### 基本の書き方

#### 省略可能な名前付き引数

required を付けない場合、呼び出し時に省略できます（未指定時は null になるため、基本はNull許容型 ? にします）。 

```dart
void greet({String? name, int? age}) {
  print('name: $name, age: $age');
}

void main() {
  greet(age: 25, name: '田中'); // 順番は自由
  greet(name: '佐藤'); // ageは省略可能（nullになる）
  greet(); // すべて省略可能
}
```

#### 必須の名前付き引数（required）

必ず値を渡してほしい引数には required を付けます。 
```dart
void createUser({required String name, int? age}) {
  print('name: $name, age: $age');
}

void main() {
  createUser(name: '鈴木'); // OK
  // createUser(); // エラー：nameは必須
}
```
#### デフォルト値（初期値）の設定

省略されたときに使われる値を = で指定できます。デフォルト値があれば null にならないため、非Null型でも書けます。 
```dart
void printMessage({String text = 'こんにちは', int count = 1}) {
  for (var i = 0; i < count; i++) {
    print(text);
  }
}

void main() {
  printMessage(); // 「こんにちは」を1回表示
  printMessage(count: 2, text: 'やあ'); // 順番を変えて指定
}
```
#### メリット

- 可読性が高い：呼び出し側で「この値が何を表しているか」が一目でわかります。
- 順番に依存しない：引数の並び順を間違えても名前で紐づくため安全です。
- 必須と任意の制御がしやすい：required やデフォルト値で柔軟に設計できます。

## Nullable parameter ?
Dartの引数につく ? は、その引数が null を許容する（Null許容型である）ことを表します。

### 主な役割と使い方

- null を渡せるようになる：String? name のように書くと、文字列だけでなく null も引数として渡せます。
- 省略可能な引数でよく使われる：初期値（デフォルト値）がないオプション引数や名前付き引数は、渡されないときに null になるため ? をつける必要があります。

```dart
// 省略された場合、age は null になる
void greet(String name, {int? age}) {
  print('$name: $age');
}

void main() {
  greet('Taro');           // Taro: null
  greet('Taro', age: 20);  // Taro: 20
}
```

### ? がない場合との違い

- String name（? なし）：null 不可。必ず String の値を渡す必要があります。
- String? name（? あり）：String だけでなく null も渡せます。

## 参考文献

- [Understanding null safety](https://dart.dev/null-safety/understanding-null-safety)