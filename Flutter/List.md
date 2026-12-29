DartのListについて

可変長（growable）: [] や List.generate で作られる標準的なリスト。
​固定長（fixed-length）: List.filled（growable: false 指定時など）で作られ、長さ変更操作で例外になります。
​2. 基本操作
用途 例 備考
参照・更新 fruits[0], fruits[1] = 'grape' 範囲外は RangeError
長さ・空判定 fruits.length, fruits.isEmpty isNotEmpty も便利
追加 fruits.add('kiwi'), fruits.addAll(['a', 'b']) 可変長のみ
挿入 fruits.insert(1, 'melon') 指定位置へ挿入
削除 fruits.remove('apple'), fruits.removeAt(0) 値またはインデックス指定
結合 final merged = [...fruits, ...tags]; スプレッド演算子（null安全なら ...?）
3. コレクション制御構文（Dart の強み）
​リテラル内に if や for を直接書けます。

final isAdmin = true;
final menu = [
  'Home',
  'Profile',
  if (isAdmin) 'Admin',
  for (var i = 1; i <= 2; i++) 'Item $i',
];

4. 変換・検索・並び替え（Iterable 系と破壊的メソッド）
​非破壊（新しい Iterable / List を返す）  
​map: final upper = fruits.map((e) => e.toUpperCase()).toList();
​where: final longNames = fruits.where((e) => e.length >= 6).toList();
​any / every / firstWhere: 条件判定・検索
​破壊的（元のリストを変更する）
​sort((a, b) => a.compareTo(b))
​shuffle()
​clear()
​5. よくある注意点
​1. 参照の共有: List.filled(3, <int>[]) のようにミュータブルな要素を共有すると、1つの変更が全要素に波及します。要素ごとに作るなら List.generate(3, (_) => <int>[]) を使います。
​2. 遅延評価（Lazy）: map や where は Iterable を返し、必要になるまで評価されないため、リストとして確定させたいときは .toList() を呼びます。
​3. イミュータブルにしたい場合: List.unmodifiable(fruits) を使うと変更操作時に例外が発生します（パッケージを使うなら built_collection や fast_immutable_collections なども選択肢）。
