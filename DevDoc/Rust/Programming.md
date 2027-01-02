### 未使用変数警告抑止
```rust
let _x = 100;
```

### 束縛されない変数
```rust
fn return_multi() -> (bool, i32, f64) {
    (true, 100, 0.123)
}

let (_, x, _) = return_multi();
```
- [Rustの変数名におけるアンダースコアの意味 | rs.nkmk.me](https://rs.nkmk.me/rust-underscore-variable/)
### エラー移譲
エラー処理を上位の判断に任せる
```rust
fn parse_with_question(s: &str) -> Result<i32, std::num::ParseIntError> {
    let i = s.parse::<i32>()?;
    Ok(i * 2)
}
```
- [Rustの?演算子でエラーやNoneを呼び出し元に委譲 | rs.nkmk.me](https://rs.nkmk.me/rust-question-mark-operator/)
### Option型
Option型は、値が存在する場合と存在しない場合を表現できる列挙型です。標準ライブラリでは、以下のように定義されています。
```rust
pub enum Option<T> {
    None,
    Some(T),
}
```
Rustでは、`null`や`undefined`のような値が存在しないため、値の有無を示すために`Option`型が使用されます。これにより、コンパイル時に値の有無を考慮しなければならないことが明示され、ヌルポインタ例外のようなランタイムエラーを防ぐことができます。
```rust
    // Option<i32>型の変数を定義する
    // 値が存在する場合はSomeに値を渡して代入する
    let val: Option<i32> = Some(100);
    //  値が存在しない場合はNoneを代入する
    let none: Option<i32> = None;
```

```rust
// 偶数の時だけ2倍の値を返す
fn get_double_value_when_even(num: i32) -> Option<i32> {
    return if (num % 2) == 0 {
        Some(num * 2)
    } else {
        None
    }
}

fn main() {
    let value = match get_double_value_when_even(10) {
        None => 0,
        Some(v) => v,
    };
    // let value = get_double_value_when_even(10).unwrap_or(0);
    println!("value is {}", value);
}
```
- [RustのOption型を理解する | TECH NOTE](https://t0k0sh1.com/rust-option-understand#:~:text=Rust%E3%81%AEOption%E5%9E%8B%E3%82%92%E7%90%86%E8%A7%A3%E3%81%99%E3%82%8B%201%20Option%E5%9E%8B%E3%81%A8%E3%81%AF%20Option%E5%9E%8B%E3%81%AF%E3%80%81%20%E5%80%A4%E3%81%8C%E5%AD%98%E5%9C%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88%E3%81%A8%E5%AD%98%E5%9C%A8%E3%81%97%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88%E3%82%92%E8%A1%A8%E7%8F%BE%E3%81%A7%E3%81%8D%E3%82%8B%E5%88%97%E6%8C%99%E5%9E%8B%20%E3%81%A7%E3%81%99%E3%80%82%20%E6%A8%99%E6%BA%96%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%A7%E3%81%AF%E3%80%81%E4%BB%A5%E4%B8%8B%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E5%AE%9A%E7%BE%A9%E3%81%95%E3%82%8C%E3%81%A6%E3%81%84%E3%81%BE%E3%81%99%E3%80%82%20...,Option%E5%9E%8B%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B%20...%203%20%E3%81%BE%E3%81%A8%E3%82%81%20Rust%E3%81%AE%20Option%20%E5%9E%8B%E3%81%AF%E3%80%81%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E5%AE%89%E5%85%A8%E6%80%A7%E3%81%A8%E6%98%8E%E7%A2%BA%E3%81%95%E3%82%92%E5%90%91%E4%B8%8A%E3%81%95%E3%81%9B%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E5%BC%B7%E5%8A%9B%E3%81%AA%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A7%E3%81%99%E3%80%82%20)
### Result型
`Result`は、リッチなバージョンの`Option`型で, 値の不在の可能性の代わりにエラーの可能性を示します。つまり、`Result<T, E>`は以下の２つの結果を持ちます。

- `Ok<T>`: 要素Tが見つかった場合
- `Err<E>`: 要素Eとともにエラーが見つかった場合

慣例により、`Ok`が期待される結果であり、`Err`は期待されない結果です。
```rust
// 数字が10以上か検証する関数
fn validate_greater_than_or_equal_to_10(num: i32) -> Result<i32, &'static str> {
    if num >= 10 {
        Ok(num)
    } else {
        Err("数字は10未満です。")
    }
}

fn main() {
    // 判定する数字を変数に代入します
    let num1: i32 = 15;
    let num2: i32 = 5;

    // 関数を使って数字が10以上かどうかを判定し、結果を表示します
    match validate_greater_than_or_equal_to_10(num1) {
        Ok(result) => println!("{}は10以上です。", result),
        Err(error) => println!("{}", error),
    }

    match validate_greater_than_or_equal_to_10(num2) {
        Ok(result) => println!("{}は10以上です。", result),
        Err(error) => println!("{}", error),
    }
}
```
- [Rust の Result 型って、やはり良いよね](https://zenn.dev/collabostyle/articles/bc48d04beffa4c)
### パターンとマッチング

- [Rust the book 要約 １８章：パターンとマッチング #Rust - Qiita](https://qiita.com/Flip451/items/26774e6f43d5b3bafdfa)
### ライフタイム
｀と続く文字(もしくは｀static)でライフタイムをコンパイラに伝えます。[Scopes - The Rust Reference](https://doc.rust-lang.org/stable/reference/names/scopes.html?highlight=lifetime#lifetime-scopes)参照。
`foo<'a>`：`foo`は`'a`というライフタイムパラメータを持ちます。
#### `'static`
 **プログラムが走っている間ずっと有効な値への参照に対してつけられる、最大のライフタイム** です。
 ```rust
 let x: &'static str = "Hello, world.";
```
####  `'static` ライフタイム **境界**
**型 `T` に `'static` ライフタイム境界がついているならば、 `T` には参照を含まない（ `T` がstruct, enum, ベクタなどであった場合にはその中身も参照ではない）ことを要請する。**

```rust
// https://doc.rust-jp.rs/book-ja/ch10-03-lifetime-syntax.html
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";

    let result = longest(string1.as_str(), string2);
    // 最長の文字列は、{}です
    println!("The longest string is {}", result);
}
```
コンパイルすると、
```
error[E0106]: missing lifetime specifier
 --> src/main.rs:2:33
  |
2 | fn longest(x: &str, y: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `x` or `y`
help: consider introducing a named lifetime parameter
  |
2 | fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  |           ++++     ++          ++          ++

For more information about this error, try `rustc --explain E0106`.
error: could not compile `playground` (bin "playground") due to 1 previous error
```


```
This error indicates that a lifetime is missing from a type. If it is an error inside a function
signature, the problem may be with failing to adhere to the lifetime elision rules (see below).

Erroneous code examples:
struct Foo1 { x: &bool }
              // ^ expected lifetime parameter
struct Foo2<'a> { x: &'a bool } // correct

struct Bar1 { x: Foo2 }
              // ^^^^ expected lifetime parameter
struct Bar2<'a> { x: Foo2<'a> } // correct

enum Baz1 { A(u8), B(&bool), }
                  // ^ expected lifetime parameter
enum Baz2<'a> { A(u8), B(&'a bool), } // correct

type MyStr1 = &str;
           // ^ expected lifetime parameter
type MyStr2<'a> = &'a str; // correct

Lifetime elision is a special, limited kind of inference for lifetimes in function signatures which
allows you to leave out lifetimes in certain cases. For more background on lifetime elision see the
book.

The lifetime elision rules require that any function signature with an elided output lifetime must
either have:

*   exactly one input lifetime
*   or, multiple input lifetimes, but the function must also be a method with a &self or &mut self
    receiver

In the first case, the output lifetime is inferred to be the same as the unique input lifetime. In
the second case, the lifetime is instead inferred to be the same as the lifetime on &self or &mut self.


Here are some examples of elision errors:

// error, no input lifetimes
fn foo() -> &str { }

// error, `x` and `y` have distinct lifetimes inferred
fn bar(x: &str, y: &str) -> &str { }

// error, `y`'s lifetime is inferred to be distinct from `x`'s
fn baz<'a>(x: &'a str, y: &str) -> &str { }
```
### Macro
[`std::fmt`](https://doc.rust-lang.org/std/fmt/)で定義される幾つかの[マクロ](https://doc.rust-jp.rs/rust-by-example-ja/macros.html)
- `format!`: フォーマットされたテキストを文字列(String)型に書き込みます。
- `print!`: `format!` と同様ですが、コンソール (io::stdout) にそのテキストを出力します。
- `println!`: `print!`: と同じですが改行が付け加えられます。
- `eprint!`: `format!` と同様ですが、標準エラー出力 (io::stderr) にそのテキストを出力します。
- `eprintln!`: `eprint!`と同じですが改行が付け加えられます。

- [Function-like macros](https://doc.rust-lang.org/reference/procedural-macros.html#function-like-procedural-macros) - `custom!(...)`
- [Derive macros](https://doc.rust-lang.org/reference/procedural-macros.html#derive-macros) - `#[derive(CustomDerive)]`
- [Attribute macros](https://doc.rust-lang.org/reference/procedural-macros.html#attribute-macros) - `#[CustomAttribute]`
### ジェネリックス
ジェネリクスとは、型と関数の機能をより汎用的に使えるようにするための機能です。ジェネリックな型パラメータはたいていの場合`<T>`で示されます。
例として、あらゆる型の引数`T`をとる _ジェネリック関数_ `foo`を定義すると:
```rust
fn foo<T>(arg: T) { ... }
struct SingleGen<T>(T);
fn generic<T>(_s: SGen<T>) {}
impl<T> GenericVal<T> {}
struct GenVal<T> {
    gen_val: T,
}
// ジェネリック型`T`の場合のメソッドをGenValに対して実装
impl<T> GenVal<T> {
    fn value(&self) -> &T {
        &self.gen_val
    }
}
```