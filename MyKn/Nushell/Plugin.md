## [Protocol](https://www.nushell.sh/contributor-book/plugins.html#protocol)
プラグインは実行可能なアプリケーションで、ストリーム上でシリアライズされたデータを交換することでNuと通信する（VSCodeプラグインとほぼ同じ方法）。ストリームは、すべてのプラグインがサポートしているstdioか、サポートされている場合はローカル・ソケット（Unixドメイン・ソケットやWindows名前付きパイプなど）です。プロトコルは2段階に分かれている。

プロトコルの第一段階は、プラグインの最初の検出を扱う。プラグインが登録されると、プラグインは実行され、その設定を返信するように求められる。コマンドと同様に、プラグインはNuに応答するシグネチャを持っている。Nuがこのシグネチャーを得ると、後にプラグインを呼び出して作業を行う方法を知ることができる。

第二段階は実際の作業である。ここでプラグインが実行され、シリアル化された入力データが送られる。そしてプラグインはシリアル化された出力データを返信する。

特にRust以外の言語でプラグインを実装しようとしている場合は、[[Plugin protocol reference]]プラグイン・プロトコルのセクションを参照してください。

## [Discovery](https://www.nushell.sh/contributor-book/plugins.html#discovery)
Nuは、設定変数`$nu.plugin-path`で定義されたファイルシステムの場所に、'plugin registry file'として知られるプラグインのレジストリを保持します。プラグインを追加するには、Nu シェルで `plugin add <path_to_plugin_executable>`を実行します。プラグインのシグネチャは、将来Nuを起動したときのためにプラグイン・レジストリ・ファイルに追加されます。すぐに利用できるようにするには、`plugin use <plugin_name>`を呼び出します。

## [Launch environment](https://www.nushell.sh/contributor-book/plugins.html#launch-environment)
stdioモードで起動すると、`stdin`と`stdout`はプラグインプロトコルで使用するためにリダイレクトされる。`stderr`は継承され、ターミナルにプリントするために使われる。

ローカルソケットモードで起動した場合、`stdin`と`stdout`はユーザーの端末とやりとりするためにも使用できます。これは、ローカルソケットが無効になっていない限り、Rustプラグインのデフォルトであり、[EngineInterface::is_using_stdio()open in new window](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.is_using_stdio)を呼び出すことで確認できます。ソケットが何らかの理由で動作しない場合、プラグインは`stdio`モードにフォールバックすることがあります。

シェルで設定された環境変数は、プラグイン呼び出しからプラグインが起動されたときに、プラグインの環境に設定されます。

プラグインは常に実行ファイルのディレクトリを作業ディレクトリとして起動されます。これは、時間とともに異なるシェルの作業ディレクトリ・コンテキストで呼び出しが送られる可能性があるためです。[EngineInterface::get_current_dir()open in new window](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.get_current_dir)を使用すると、呼び出しのコンテキストの現在の作業ディレクトリを判別できます。詳細は[current directory](#Current-directory)を参照。
## [Creating a plugin (in Rust)](https://www.nushell.sh/contributor-book/plugins.html#creating-a-plugin-in-rust)

このセクションでは、Rustを使ってNuプラグインを作成する手順を説明します。

プロジェクトを作成しよう。この例では、渡された文字列の長さを返す単純な`len`コマンドを作成します。

まず最初に、プラグインを作成します：
```sh
cargo new nu_plugin_len
cd nu_plugin_len
```
次に、`nu`をプロジェクトの依存関係に追加する。
```sh
cargo add nu-plugin nu-protocol
```
`Cargo.toml`ファイルは以下のようになるはずです。
```toml
[package]
name = "nu_plugin_len"
version = "0.1.0"
edition = "2021"

[dependencies]
nu-plugin = "0.92.0" # These version numbers may differ
nu-protocol = "0.92.0"
```
これで`src/main.rs`を開き、プラグインを作ることができる。
```rust
use nu_plugin::{EvaluatedCall, JsonSerializer, serve_plugin};
use nu_plugin::{EngineInterface, Plugin, PluginCommand, SimplePluginCommand};
use nu_protocol::{LabeledError, Signature, Type, Value};

struct LenPlugin;

impl Plugin for LenPlugin {
    fn commands(&self) -> Vec<Box<dyn PluginCommand<Plugin = Self>>> {
        vec![
            Box::new(Len),
        ]
    }
}

struct Len;

impl SimplePluginCommand for Len {
    type Plugin = LenPlugin;

    fn name(&self) -> &str {
        "len"
    }

    fn usage(&self) -> &str {
        "calculates the length of its input"
    }

    fn signature(&self) -> Signature {
        Signature::build(PluginCommand::name(self))
            .input_output_type(Type::String, Type::Int)
    }

    fn run(
        &self,
        _plugin: &LenPlugin,
        _engine: &EngineInterface,
        call: &EvaluatedCall,
        input: &Value,
    ) -> Result<Value, LabeledError> {
        let span = input.span();
        match input {
            Value::String { val, .. } => Ok(
                Value::int(val.len() as i64, span)
            ),
            _ => Err(
                LabeledError::new("Expected String input from pipeline")
                    .with_label(
                        format!("requires string input; got {}", input.get_type()),
                        call.head,
                    )
            ),
        }
    }
}

fn main() {
    serve_plugin(&LenPlugin, JsonSerializer)
}
```
ここではいくつかの可動部分があるので、ひとつひとつ分解してみよう。

まずはメイン：
```rust
fn main() {
    serve_plugin(&LenPlugin, JsonSerializer)
}
```
`main()`では、`serve_plugin`関数を呼び出すだけです。この関数は、プラグインの呼び出し、JSONのシリアライズ/デシリアライズの処理、値とエラーの`Nu`への返送を代行してくれる。これを起動するには、`Plugin trait`を実装したものと`PluginEncoder trait`を実装したものを渡します。Nuがサポートするシリアライズ形式の選択肢が与えられる。通常、Rustで書かれたプラグインは`MsgPackSerializer`を使用するはずです。

上記の`main()`は`SimplePluginCommand`の実装で、プラグインが公開するlenコマンドのためのものです。`PluginCommand`ではなく`SimplePluginCommand`を使うのは、実装をシンプルにしてストリームを扱わないようにするためです。この特徴をどのように実装するか見てみましょう：
```rust
impl SimplePluginCommand for Len {
    type Plugin = LenPlugin;

    // ...
}
```
最初に、コマンドが期待するプラグイン・タイプを指定する。これにより、`run()`でそのプラグインへの参照を受け取ることができ、コマンド間で状態を共有するために使用することができる。
```rust
impl SimplePluginCommand for Len {
    // ...


    fn name(&self) -> &str {
        "len"
    }

    fn usage(&self) -> &str {
        "calculates the length of its input"
    }

    fn signature(&self) -> Signature {
        Signature::build(PluginCommand::name(self))
            .input_output_type(Type::String, Type::Int)
    }

    // ...
}
```
この実装にはいくつかの方法が必要である。まず、コマンドの`名前(name)`を定義します。これは、ユーザーがコマンドを実行するためにプロンプトやスクリプトで入力するものです。これは、ユーザーがコマンドの実行内容を知るための短い文書文字列で、補完やヘルプに表示されます。最後に、コマンドの引数と型を指定するシグネチャを定義します。

Nuに名前が "len "であることを伝え、ヘルプに表示するための基本的な説明を与え、文字列が渡されることを期待し、整数を返すことを宣言する。

次に、`run`の実装では、このプラグインに値が流れ込んでくるときの処理方法を説明する。ここでは、文字列であると予想されるValue型を受け取ります。また、`Value`かエラーを返します。
```rust
impl SimplePluginCommand for Len {
    // ...

    fn run(
        &self,
        _plugin: &LenPlugin,
        _engine: &EngineInterface,
        call: &EvaluatedCall,
        input: &Value,
    ) -> Result<Value, LabeledError> {
        let span = input.span();
        match input {
            Value::String { val, .. } => Ok(
                Value::int(val.len() as i64, span)
            ),
            _ => Err(
                LabeledError::new("Expected String input from pipeline")
                    .with_label(
                        format!("requires string input; got {}", input.get_type()),
                        call.head,
                    )
            ),
        }
    }
}
```
Rustのパターン・マッチを使って、入力された`Value`の型をチェックし、文字列であればそれを操作する。この値にはスパンも含まれているので、値がどこから来たのかがわかります。値が文字列でない場合はエラーを出し、問題の原因となっている値がどこから来たのかをユーザーに知らせます。エラー時には、`call.head`を`span`として使用し、Nuがエラー・メッセージの中で問題のあるコマンド名に下線を引くことができるようにしている。

私たちの`Len`コマンドはパラメータを必要としないが、もしパラメータが必要であれば、`EvaluatedCall`から取得する。
```rust
struct Len;
```
`len`はフィールドを持たないユニット構造体として定義されており、プラグイン内のコマンドの型定義としてはこれが最も一般的である。しかし、必要であれば、ここで状態を保持することもできる`len`のすべての呼び出しは同じ参照を共有する。

その上で、`Plugin` traitを実装した`LenPlugin`の定義を見てみよう：
```rust
struct LenPlugin;

impl Plugin for LenPlugin {
    fn commands(&self) -> Vec<Box<dyn PluginCommand<Plugin = Self>>> {
        vec![
            Box::new(Len),
        ]
    }
}
```
ここでも`LenPlugin`用のユニット構造体を使用しているが、必要に応じてプラグインの状態を置く場所として推奨される。すべてのコマンドはプラグインタイプへの参照も取得する。これは最終的に`main()`の`serve_plugin()`に渡すものである。

`Plugin`で唯一必要なメソッドは、プラグインのコマンドを初期化する`commands()`である。ボックス化された`dyn`参照が使用され、異なるコマンドタイプをすべて単一のリストに保持できるようになっている。コマンド名によるディスパッチは、`serve_plugin()`の中で、シグネチャで定義された名前（ここではlen）を見て自動的に処理される。プラグインには多くのコマンドを含めることができるので、さらにコマンドを追加する場合は`commands()`が返すリストに追加します。

最後に、ファイルの先頭を見てみよう：
```rust
use nu_plugin::{serve_plugin, JsonSerializer, EvaluatedCall};
use nu_plugin::{Plugin, PluginCommand, SimplePluginCommand, EngineInterface};
use nu_protocol::{LabeledError, Signature, Type, Value};
```
ここでは、プラグインを作成するために必要なすべてのもの（型や関数）をインポートする。

プラグインが完成したら、あとはインストールするだけです。
```rust
> cargo install --path .
# nushell only (run with `nu -c` if not in nushell)
> plugin add ~/.cargo/bin/nu_plugin_len # add .exe on Windows
```
プラグインのインストール中にすでに`nu`を起動している場合は、プラグインを読み込むことができるように`nu`を再起動するか、`plugin use`を呼び出してすぐに読み込むようにしてください：
```rust
> plugin use len # the name of the plugin (without `nu_plugin_`)
```
`nu`が起動すると、プラグインを検出し、そのコマンドをスコープに追加する。
```text
> nu
> "hello" | len
5
> help len
calculates the length of its input

Usage:
  > len

Flags:
  -h, --help - Display the help message for this command

Signatures:
  <string> | len -> <int>
```
`plugin list`を実行すると、このNuセッションに現在登録されていて利用可能なすべてのプラグインが、実行中かどうか、実行中の場合はそのプロセスIDも含めて表示されます。

## [Using streams in plugins](https://www.nushell.sh/contributor-book/plugins.html#using-streams-in-plugins)
私たちのプラグインに実装した`SimplePluginCommand trait`はストリーミング入出力をサポートしていません。もしプラグインを拡張してリストの長さを決定できるようにしたいのであれば、ストリームであるリスト全体を消費する必要がないのは便利でしょう。代わりに`PluginCommand`を実装することでこれを実現できます。
```rust
// add these imports:
use nu_protocol::{IntoPipelineData, PipelineData};
// ...

// change SimplePluginCommand to PluginCommand:
impl PluginCommand for Len {
    type Plugin = LenPlugin;

    // ...

    fn signature(&self) -> Signature {
        // ... add the list type to the signature
        Signature::build(PluginCommand::name(self))
            .input_output_types(vec![
                (Type::String, Type::Int),
                (Type::List(Type::Any.into()), Type::Int),
            ])
    }

    // ... and change input and output types to PipelineData
    fn run(
        &self,
        _plugin: &LenPlugin,
        _engine: &EngineInterface,
        call: &EvaluatedCall,
        input: PipelineData,
    ) -> Result<PipelineData, LabeledError> {
        // Check if the input is a stream or list
        match input {
            PipelineData::ListStream(..) |
            PipelineData::Value(Value::List { .. }, _) => {
                // Count the iterable's elements
                let length = input.into_iter().count();
                Ok(
                    Value::int(length as i64, call.head).into_pipeline_data()
                )
            },
            input => {
                // Handle a string
                let span = input.span().unwrap_or(call.head);
                let value = input.into_value(span);
                match &value {
                    Value::String { val, .. } => Ok(
                        Value::int(val.len() as i64, value.span()).into_pipeline_data()
                    ),
                    _ => Err(
                        LabeledError::new(
                            "Expected String or iterable input from pipeline",
                        ).with_label(
                            format!(
                                "requires string or iterable input; got {}",
                                value.get_type(),
                            ),
                            call.head,
                        )
                    ),
                }
            }
        }
    }
}
```
この変更により、リスト（たとえ長いものでも）をコマンドにパイプし、その長さを得ることができる：
```sh
$ seq 1 10000 | len
10000
```
`run()`は`PipelineData`も返すので、プラグインがストリームを生成することも、ストリームを変換することも可能である。例えば、プラグインがすべての整数を2倍するとします：
```rust
fn run(..., input: PipelineData) -> Result<PipelineData, ShellError> {
    Ok(input.map(|value| {
        let span = value.span();
        match value.as_int() {
            Ok(int) => Value::int(int * 2, span),

            // In list streams (i.e., lists of `Value`), errors are always represented by
            // `Value::Error`.
            Err(err) => Value::error(err, span),
        }
    }))
}
```
入力も出力もストリーミングなので、無限ストリームでも機能する：
```sh
$ generate 0 { |n| {out: $n, next: ($n + 1)} } | plugin
0
2
4
6
8
# ...
```
## [Plugin configuration](https://www.nushell.sh/contributor-book/plugins.html#plugin-configuration)
ユーザーがプラグインに設定を提供することは可能です。`motd`というプラグインの場合：
```rust
$env.config.plugins = {
    motd: {
        message: "Nushell rocks!"
    }
}
```
プラグインの設定は、[`EngineInterface::get_plugin_config`](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.get_plugin_config)で取得できます。
```rust
use nu_plugin::*;
use nu_protocol::{Signature, Type, Value};

struct MotdPlugin;

impl Plugin for MotdPlugin {
    fn commands(&self) -> Vec<Box<dyn PluginCommand<Plugin = Self>>> {
        vec![
            Box::new(Motd),
        ]
    }
}

struct Motd;

impl SimplePluginCommand for Motd {
    type Plugin = MotdPlugin;

    fn name(&self) -> &str {
        "motd"
    }

    fn usage(&self) -> &str {
        "Message of the day"
    }

    fn signature(&self) -> Signature {
        Signature::build(PluginCommand::name(self))
            .input_output_type(Type::Nothing, Type::String)
    }

    fn run(
        &self,
        _plugin: &MotdPlugin,
        engine: &EngineInterface,
        call: &EvaluatedCall,
        _input: &Value,
    ) -> Result<Value, LabeledError> {
        if let Some(config) = engine.get_plugin_config()? {
            let message = config.get_data_by_key("message")
                .ok_or_else(
                    || LabeledError::new("Message not present in config")
                        .with_label("add the `message` key here", config.span())
                )?;
            Ok(Value::string(message.as_str()?, call.head))
        } else {
            Err(LabeledError::new("Config for `motd` not set in $env.config.plugins"))
        }
    }
}

fn main() {
    serve_plugin(&MotdPlugin, MsgPackSerializer)
}
```
例
```sh
> $env.config.plugins.motd = {message: "Nushell rocks!"}
> motd
Nushell rocks!
```
## [Evaluating closures](https://www.nushell.sh/contributor-book/plugins.html#evaluating-closures)
プラグインは、[`EngineInterface::eval_closureopen in new window`](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.eval_closure)または[`eval_closure_with_streamopen in new window`](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.eval_closure_with_stream)を使用してクロージャを受け入れ、評価することができます。
```rust
use nu_plugin::*;
use nu_protocol::{PipelineData, Signature, SyntaxShape, Type, Value};

struct MyEachPlugin;

impl Plugin for MyEachPlugin {
    fn commands(&self) -> Vec<Box<dyn PluginCommand<Plugin = Self>>> {
        vec![
            Box::new(MyEach),
        ]
    }
}

struct MyEach;

impl PluginCommand for MyEach {
    type Plugin = MyEachPlugin;

    fn name(&self) -> &str {
        "my-each"
    }

    fn usage(&self) -> &str {
        "Run closure on each element of a list"
    }

    fn signature(&self) -> Signature {
        Signature::build(PluginCommand::name(self))
            .required(
                "closure",
                SyntaxShape::Closure(Some(vec![SyntaxShape::Any])),
                "The closure to evaluate",
            )
            .input_output_type(Type::ListStream, Type::ListStream)
    }

    fn run(
        &self,
        _plugin: &MyEachPlugin,
        engine: &EngineInterface,
        call: &EvaluatedCall,
        input: PipelineData,
    ) -> Result<PipelineData, LabeledError> {
        let engine = engine.clone();
        let closure = call.req(0)?;
        Ok(input.map(move |item| {
            let span = item.span();
            engine.eval_closure(&closure, vec![item.clone()], Some(item))
                .unwrap_or_else(|err| Value::error(err, span))
        }, None)?)
    }
}

fn main() {
    serve_plugin(&MyEachPlugin, MsgPackSerializer)
}
```
`my-each`は`each`と同じように機能する：
```sh
> [1 2 3] | my-each { |i| $i * 2 }
╭───┬───╮
│ 0 │ 2 │
│ 1 │ 4 │
│ 2 │ 6 │
╰───┴───╯
```
現在のところ、クロージャはプラグインに送信するのに有効な値しか参照できません。つまり、他のプラグインからのカスタム値は許可されません。これは将来のリリースで修正されるでしょう。

## [Custom values](https://www.nushell.sh/contributor-book/plugins.html#custom-values)
プラグインは、エンジン内にプラグイン固有のデータを埋め込むカスタム値を作成できます。Rust では、このデータは bincodeopen in new window を使用して自動的にシリアライズされるため、[bincode](https://crates.io/crates/bincode) と互換性のある Serialize および Deserialize 実装を持つ型に CustomValueopen in new window trait を実装するだけです。これには、`#[serde(skip_serializing_if = "...")]`や`#[serde(untagged)]`など、フィールド名やフィールドの存在に依存するような属性も含まれます。[typetag](https://crates.io/crates/typetag)を使用して、正しいカスタム値の型を再構築します。

カスタム値を`Value`に埋め込むには、[`Value::custom()`](https://docs.rs/nu-protocol/latest/nu_protocol/enum.Value.html#method.custom_value)を使います。最小限の例：
```rust
use nu_protocol::{CustomValue, ShellError, Span, Value, record};
use serde::{Deserialize, Serialize};
use std::any::Any;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum Animal {
    Dog {
        name: String,
        woof: bool,
    },
    Cat {
        name: String,
        meow: bool,
    },
}

#[typetag::serde]
impl CustomValue for Animal {
    fn clone_value(&self, span: Span) -> Value {
        Value::custom_value(Box::new(self.clone()), span)
    }

    fn value_string(&self) -> String {
        // The type name
        "Animal".into()
    }

    fn to_base_value(&self, span: Span) -> Result<Value, ShellError> {
        // Construct a simple Nushell value that makes sense here.
        // It must not be a custom value.
        Ok(match self {
            Animal::Dog { name, woof } => Value::record(record! {
                "type" => Value::string("dog", span),
                "name" => Value::string(name, span),
                "woof" => Value::bool(*woof, span),
            }, span),
            Animal::Cat { name, meow } => Value::record(record! {
                "type" => Value::string("cat", span),
                "name" => Value::string(name, span),
                "meow" => Value::bool(*meow, span),
            }, span),
        })
    }

    fn as_any(&self) -> &dyn Any {
        self
    }
}

// Use the custom value
Value::custom(Box::new(Animal::Dog {
    name: "Rex".into(),
    woof: true,
}), call.head)
```
また、セルパス(`$my_custom_value.field`など)、演算子(++など)、比較(ソートなど)などの機能がサポートされています。

### [Drop notification](https://www.nushell.sh/contributor-book/plugins.html#drop-notification)
`Nushell`に、渡されたカスタム値のすべてのコピーがスコープ外になり、使用されなくなったときに知らせてもらうことができる：
```rust
impl CustomValue for Animal {
    // ...
    fn notify_plugin_on_drop(&self) -> bool {
        true
    }
}
```
通知は[`custom_value_dropped()`](https://docs.rs/nu-plugin/latest/nu_plugin/trait.Plugin.html#method.custom_value_dropped)を介してプラグインに送信されます：
```rust
impl Plugin for AnimalPlugin {
    // ...
    fn custom_value_dropped(
        &self,
        engine: &EngineInterface,
        custom_value: Box<dyn CustomValue>,
    ) {
        if let Some(animal) = custom_value.as_any().downcast_ref::<Animal>() {
            eprintln!("Animal dropped: {:?}", animal);
        }
    }
}
```
プラグインからエンジンに送信されるカスタム値はすべて、ドロップチェックのための新しいユニークな値としてカウントされます。カスタム値を引数として受け取り、その後にそれを返すと、値のデータが同じであっても、おそらく2つのドロップ通知を受け取ることになります。これは、カスタム値を使用してカウントハンドルを参照しようとする場合に影響します。

完全な例については、[`nu_plugin_custom_values`](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html) プラグインの [`DropCheck`](https://github.com/nushell/nushell/blob/main/crates/nu_plugin_custom_values/src/drop_check.rs)を参照してください。
## [Manipulating the environment](https://www.nushell.sh/contributor-book/plugins.html#manipulating-the-environment)


環境変数は[`EngineInterface`](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html)から取得または設定できる。例えば
```rust
// Get the PATH environment variable
let paths: Value = engine.get_env_var("PATH")?;
// Get all environment variables
let envs: HashMap<String, Value> = engine.get_env_vars()?;
// Set an environment variable
engine.add_env_var("FOO", Value::string("bar", call.head))?;
```
プラグイン呼び出し中に設定された環境変数は、プラグイン呼び出しが返された後に呼び出し元のスコープで使用できるようになり、プラグイン呼び出し中の他のエンジン呼び出し（クロージャ評価など）からも見えるようになります。プラグイン呼び出しが応答を返した後（たとえば、プラグイン呼び出しの結果としてストリームが生成されている間）に環境変数を設定しても、呼び出し元のスコープの環境には影響しません。

### [Current directory](https://www.nushell.sh/contributor-book/plugins.html#current-directory)
先に起動環境のセクションで述べたように、プラグインは常に実行ファイルのディレクトリで起動される。これは、シェル・コンテキストのカレント・ディレクトリが正しく処理されるようにするための意図的なものです。ファイルシステムのパスで動作するプラグインでは、相対パスは常に[EngineInterface::get_current_dir()](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.get_current_dir)によって返されるパスと結合する必要があります：
```rust
use std::path::Path;
use nu_protocol::Spanned;

let relative_path: Spanned<String> = call.req(0)?;
let absolute_path = Path::new(&engine.get_current_dir()?).join(&provided_path.item);

// For example:
if absolute_path.exists() {
    return Err(
        LabeledError::new(format!("{} does not exist", absolute_path.display()))
            .with_label("file not found", relative_path.span)
    );
}
```
複数のスレッドが同時に異なる作業ディレクトリで呼び出しを処理している可能性があるため、プラグインのプロセス作業ディレクトリを（`std::env::set_current_dir()`などで）呼び出しコンテキストからカレントディレクトリに変更するのは（少なくともRustでは）安全ではないことに注意すること。

## [Plugin garbage collection](https://www.nushell.sh/contributor-book/plugins.html#plugin-garbage-collection)
Nuにはプラグイン・ガベージ・コレクターが付属しており、ユーザーの設定に従って、アクティブに使用されなくなったプラグインを自動的に停止します。プラグインは、以下のすべてが真である場合、ガベージコレクションのために非アクティブとみなされます：

1. まだ応答を送信していない保留中のプラグイン呼び出しがない。
2. 現在、レスポンスの一部としてストリームを書き込んでいない。
3. ガベージコレクションから明示的にオプトアウトしていない。
以下の場合、プラグインはアクティブとはみなされないことに注意してください：

- プラグインのカスタム値がNuエンジンに保持されている。
- アクティブなプラグイン呼び出し/応答ストリームの外部で、エンジンが生成したストリームを読み取ること。
- 別のスレッドでバックグラウンドで作業を行う
- 上記以外のもの
プラグインが Nu によって停止されるとき、それらは強制終了されません。その代わりに、Nuはプラグインをアクティブに使用しているものが終了するまで待機し、Goodbyeを送信して標準入力をクローズすることがあります。
### [Disabling garbage collection](https://www.nushell.sh/contributor-book/plugins.html#disabling-garbage-collection)
プラグインがガベージコレクションされないことがすでに保証されているケース以外のユースケースをサポートするために、プラグインが望むようにガベージコレクションを無効にし、再び有効にするオプションが提供されています。Rustのコードでは、[EngineInterface::set_gc_disabled](https://docs.rs/nu-plugin/latest/nu_plugin/struct.EngineInterface.html#method.set_gc_disabled)を呼び出すことで設定できます：
```rust
engine.set_gc_disabled(true); // Turn off garbage collection
engine.set_gc_disabled(false); // Turn it back on
```
このオプションはプラグインに対してグローバルであり、プラグイン呼び出しの範囲を超えて持続する。他の言語では、GcDisabledオプションはいつでも送ることができます：
```rust
{
  "Option": {
    "GcDisabled": true
  }
}
```
ガベージコレクションをオプトアウトしても、ユーザーが`plugin stop`コマンドで明示的にプラグインを停止することは止められないことに注意してください。ガベージコレクションを無効にすることは、プラグインが稼働し続ける正当な理由がない限りお勧めしません。例えば、データをメモリに保持する、バックグラウンド処理を行う、ソケットやファイルのような共有リソースを開いたままにする、などです。適切に解釈されるために必要なすべてのデータを含むカスタム値の場合、プラグインは必要に応じていつでも再起動できます。

プラグインの起動に特に時間がかかる場合は、ガベージコレクションの設定を変更して`stop_after`の期間を長くするか、プラグインのガベージコレクションを完全に無効にすることをユーザーに勧めることができます。

## [Testing plugins](https://www.nushell.sh/contributor-book/plugins.html#testing-plugins)
Rust ベースのプラグインは [nu-plugin-test-support](https://docs.rs/nu-plugin-test-support/)を使ってテストを書くことができます。例は自動的にテストされます：
```rust
use nu_protocol::{Example, ShellError, Value};
use nu_plugin::PluginCommand;

struct FibPlugin;
struct Fib;

// ...

impl PluginCommand for Fib {
    type Plugin = FibPlugin;

    fn name(&self) -> &str {
        "fib"
    }

    // ...

    fn examples(&self) -> Vec<Example> {
        vec![
            Example {
                example: "fib 20",
                description: "Compute the 20th Fibonacci number",
                result: Some(Value::test_int(6765))
            },
        ]
    }

    // ...
}

#[test]
fn test_examples() -> Result<(), ShellError> {
    use nu_plugin_test_support::PluginTest;

    PluginTest::new("fib", FibPlugin.into())?.test_examples(&Fib)
}
```

入力テストを含む手動テストも、`.eval()` や `.eval_with()` で作成できます：
```rust
#[test]
fn test_fib_on_input() -> Result<(), ShellError> {
    use nu_plugin_test_support::PluginTest;
    use nu_protocol::{IntoPipelineData, Span};

    // this would be identical to `20 | fib`, but anything can be passed,
    // including a stream
    let result = PluginTest::new("fib", FibPlugin.into())?
        .eval_with("fib", Value::test_int(20).into_pipeline_data())?
        .into_value(Span::test_data());

    assert_eq!(Value::test_int(6765), result);
}
```
テスト内の Nu コンテキストは非常に基本的なもので、プラグインコマンドと [nu-cmd-lang](https://docs.rs/nu-cmd-lang/)のコア言語キーワードを含むだけです。他のコマンドでプラグインをテストする必要がある場合は、それらのクレートをインクルードし、`.add_decl()` を使ってコンテキストにインクルードすることができます：
```rust
#[test]
fn test_fib_with_sequence() -> Result<(), ShellError> {
    use nu_command::Seq;
    use nu_plugin_test_support::PluginTest;

    let result = PluginTest::new("fib", FibPlugin.into())?
        .add_decl(Box::new(Seq))?
        .eval("seq 1 10 | fib")?;

    assert_eq!(10, result.into_iter().count());
}
```
この場合、テストのコンパイル時間が長くなることに注意してください。

カスタム値に対するテストも完全にサポートされていますが、 プラグインとエンジンの間でカスタム値に発生するシリアライズを安全に通過できるように、 シリアライズとデシリアライズが行われます。

## [Under the hood](https://www.nushell.sh/contributor-book/plugins.html#under-the-hood)
RustでNuプラグインを書くのは、Nu自体の一部であり、インターフェイスプロトコルを定義している`nu-plugin`と`nu-protocol`クレートを利用できるので便利です。他の言語でプラグインを書くには、自分でそのプロトコルを実装する必要があります。RustでNuプラグインを書くことが目的であれば、ここでやめても構いません。低レベルのプラグイン・インターフェースを探求したり、Pythonなどの他の言語でプラグインを書きたい場合は、このまま読み進めてください。

通常、Nuはプラグインを実行し、どのデータをプラグインに渡すか、レスポンスをどのように解釈するかを知っています。ここではそれを手動で行う。プラグインは、Nuのように（bashやzshのような）通常のシェルを使って遊ぶことになる。

このセクションを読んでいる間は、[[Plugin protocol reference]]のドキュメントをリファレンスとして手元に置いておくことをお勧めします。

上記で説明したRustプラグインをビルドしたと仮定して、`--stdio`でプラグインを実行し、私たちと通信できるようにしてみましょう：
```sh
./target/release/nu_plugin_len --stdio
json
```
起動時にアプリケーションはキーワード`json`を表示し、STDINへの入力をブロックする。これは、プラグインがMsgPackではなくJSONプロトコルで通信したいことをNuに伝える。JSONプロトコルでは、プラグインはstdinに書き込まれた各JSONオブジェクトをリッスンし、それに応じて応答する。改行は必須ではありませんが、通常ターミナルはデフォルトでラインバッファを使用しているため、エンターキーを押す前にプラグインが入力を見ることはありません。

最初にHelloメッセージを送信することで、プラグインの初期登録をシミュレートすることができます。Nu がプラグインを互換性のあるエンジンで動作させるための重要な要素であるため、`"version"` にはプラグインがビルドされた`nu-plugin`のバージョンを使用することが重要です。
```json
{
  "Hello": {
    "protocol": "nu-plugin",
    "version": "0.90.2",
    "features": []
  }
}
```
その後、ID 0のプラグインにSignatureコールを送る：
```json
{
  "Call": [0, "Signature"]
}
```
それをまとめるとこうなる：
```sh
./target/release/nu_plugin_len --stdio
json{"Hello":{"protocol":"nu-plugin","version":"0.90.2","features":[]}}
{"Hello":{"protocol":"nu-plugin","version":"0.90.2","features":[]}}
{"Call":[0,"Signature"]}
{"CallResponse":[0, {"Signature":[{"sig":{"name":"len","usage":"calculates the length of its input","extra_usage":"","search_terms":[],"required_positional":[],"optional_positional":[],"rest_positional":null,"vectorizes_over_list":false,"named":[{"long":"help","short":"h","arg":null,"required":false,"desc":"Display the help message for this command","var_id":null,"default_value":null}],"input_type":"String","output_type":"Int","input_output_types":[],"allow_variants_without_examples":false,"is_filter":false,"creates_scope":false,"allows_unknown_args":false,"category":"Default"},"examples":[]}]}]}
```
プラグインは署名をJSONとしてシリアライズして表示します。読みやすくするために再フォーマットします。
```json
{
  "Signature": [
    {
      "sig": {
        "name": "len",
        "usage": "calculates the length of its input",
        "extra_usage": "",
        "search_terms": [],
        "required_positional": [],
        "optional_positional": [],
        "rest_positional": null,
        "vectorizes_over_list": false,
        "named": [
          {
            "long": "help",
            "short": "h",
            "arg": null,
            "required": false,
            "desc": "Display the help message for this command",
            "var_id": null,
            "default_value": null
          }
        ],
        "input_type": "String",
        "output_type": "Int",
        "input_output_types": [],
        "allow_variants_without_examples": false,
        "is_filter": false,
        "creates_scope": false,
        "allows_unknown_args": false,
        "category": "Default"
      },
      "examples": []
    }
  ]
}
```
このシグネチャは、ヘルプメッセージのフォーマットやタイプ認識タブ補完のサポートと同様に、プラグインからデータを受け渡しするために必要なすべてを Nu に伝えます。これらのフィールドの完全な説明はこのチュートリアルの範囲を超えていますが、レスポンスは単に `nu-plugin` crate の [PluginSignature](https://docs.rs/nu-protocol/latest/nu_protocol/struct.PluginSignature.html)構造体をシリアライズしたものです。

それでは、呼び出しをシミュレートしてみましょう。上記では、`"hello" | len`というコマンドを実行してNu内でプラグインをテストし、`5`というレスポンスを得ました。もちろん、これはNuを強力にしている型付きデータ処理のすべてを隠している。
```sh
$ echo '{"Hello":{"protocol":"nu-plugin","version":"0.90.2","features":[]}}{"Call":[0,{"Run":{"name":"len","call":{"head":{"start":100953,"end":100957},"positional":[],"named":[]},"input":{"Value":{"String":{"val":"hello","span":{"start":100953,"end":100957}}}}}}]}' | target/release/nu_plugin_len --stdio
json{"Hello":{"protocol":"nu-plugin","version":"0.90.2","features":[]}}
{"PipelineData":{"Value":{"Int":{"val":5,"span":{"start":100953,"end":100957}}}}}
```
プラグインを起動し、標準入力に以下のようなRun pluginコールを渡した：
```json
{
  "Run": {
    "name": "len",
    "call": {
      "head": {
        "start": 100953,
        "end": 100957
      },
      "positional": [],
      "named": []
    },
    "input": {
      "Value": {
        "String": {
          "val": "hello",
          "span": {
            "start": 100953,
            "end": 100957
          }
        }
      }
    }
  }
}
```
つまり、"hello "という文字列をlenに渡すと、次のようなPipelineDataのレスポンスが返ってきた：
```json
{
  "PipelineData": {
    "Value": {
      "Int": {
        "val": 5,
        "span": {
          "start": 100953,
          "end": 100957
        }
      }
    }
  }
}
```

を整数5で表し、後でエラーメッセージに役立つかもしれないソーススパン情報を保存する。

Pythonのような非Rust言語でプラグインを実装する場合は、この入出力のシリアライズを管理する必要があります。プロトコル自体の詳細については、プロトコルのドキュメントを参照してください。
## [Creating a plugin (in Python)](https://www.nushell.sh/contributor-book/plugins.html#creating-a-plugin-in-python)
Nuに同梱されているプラグイン・インターフェイス・ライブラリの恩恵は受けられませんが、前のセクションで学んだ知識を使えば、他のプログラミング言語でプラグインを作成することもできます。このセクションでは、同じlenプラグインをPythonで書いてみます。

まず、完全なプラグインを見てみましょう：
```python
#!/usr/bin/env python3
import json
import sys


def signature():
    return {
        "sig": {
            "name": "len",
            "usage": "calculates the length of its input",
            "extra_usage": "",
            "search_terms": [],
            "required_positional": [],
            "optional_positional": [],
            "rest_positional": None,
            "vectorizes_over_list": False,
            "named": [],
            "input_type": "String",
            "output_type":"Int",
            "input_output_types":[],
            "allow_variants_without_examples": True,
            "is_filter": False,
            "creates_scope": False,
            "allows_unknown_args":False,
            "category":"Default"
        },
        "examples": []
    }


def send_encoder():
    sys.stdout.write(chr(4))
    for ch in "json":
        sys.stdout.write(chr(ord(ch)))
    sys.stdout.flush()


def send_hello():
    hello = {
        "Hello": {
            "protocol": "nu-plugin",
            "version": "0.90.2",
            "features": []
        }
    }
    sys.stdout.writelines([json.dumps(hello)])
    sys.stdout.flush()


def send_response(id, response):
    msg = {
        "CallResponse": [id, response]
    }
    sys.stdout.writelines([json.dumps(msg)])
    sys.stdout.flush()


def send_error(id, error_msg, span):
    error = {
        "Error": {
            "label": "Len Error",
            "msg": error_msg,
            "span": span,
        }
    }
    send_response(id, error)


def handle_call(id, call_info):
    try:
        input = call_info["input"]["Value"]["String"]
        output = {
            "PipelineData": {
                "Value": {
                    "Int": {
                        "val": len(input["val"]),
                        "span": input["span"]
                    }
                }
            }
        }
        send_response(id, output)
    except:
        send_error(
            id,
            "Could not process input",
            call_info["call"]["head"]["span"]
        )


if __name__ == "__main__":
    send_encoder()
    send_hello()
    for line in sys.stdin:
        input = json.loads(line)
        if "Hello" in input:
            pass
        elif input == "Goodbye":
            break
        elif "Call" in input:
            [id, call] = input["Call"]
            if call == "Signature":
                send_response(id, {"Signature": [signature()]})
            elif "Run" in call:
                handle_call(id, call["Run"])
            else:
                send_error(id, "Unknown call passed to plugin", {"start": 0, "end": 0})
        else:
            sys.stderr.writelines(["Unknown message passed to plugin"])
            sys.exit(1)
```
注：パイソンをもっと堅牢にする方法もあるが、ここでは説明を助けるためにシンプルにしてある。

このプラグインがどのように動作するのか、下から上に見ていきましょう：
```python
if __name__ == "__main__":
    send_encoder()
    send_hello()
    for line in sys.stdin:
        input = json.loads(line)
        if "Hello" in input:
            pass
        elif input == "Goodbye":
            break
        elif "Call" in input:
            [id, call] = input["Call"]
            if call == "Signature":
                send_response(id, {"Signature": [signature()]})
            elif "Run" in call:
                handle_call(id, call["Run"])
            else:
                send_error(id, "Unknown call passed to plugin", {"start": 0, "end": 0})
        else:
            sys.stderr.writelines(["Unknown message passed to plugin"])
            sys.exit(1)
```
このプラグインでは、2つの基本的な役割を果たす必要がある。プラグイン設定のリクエストに応答することと、実際のフィルタリングを行うことだ。このコードはメインルーチンとして機能し、Nuからのメッセージに応答して何らかの処理を行い、レスポンスを返す。
```python
def send_encoder():
    sys.stdout.write(chr(4))
    for ch in "json":
        sys.stdout.write(chr(ord(ch)))
    sys.stdout.flush()


def send_hello():
    hello = {
        "Hello": {
            "protocol": "nu-plugin",
            "version": "0.90.2",
            "features": []
        }
    }
    sys.stdout.writelines([json.dumps(hello)])
    sys.stdout.flush()
```
プラグインが最初にしなければならないことは、希望するシリアライズ形式（この場合はJSON）を書き出すことだ。これは`send_encoder()`メソッドで行う。そして、`send_hello()`を使ってHelloメッセージを送信し、Nuとの互換性を知らせます。そして、Nuから送られてくるJSONシリアライズされたメッセージを読みます。Nuは常に各メッセージを1行で送信するので、単純に各入力行を読み込んで別々にパースする。

各コールにはID番号が付きますが、これは`CallResponse`（エラーを含む）のために保持する必要があります。

Signatureリクエストが送られてきたら、このプラグインの`Signature`で応答する。これは、コマンドがどのように呼び出されるべきかをNuに伝えるためのちょっとした情報である。

Runリクエストが送られると、提供されたJSONを解析し、リクエストに応答する。
```python
def handle_call(id, call_info):
    try:
        input = call_info["input"]["Value"]["String"]
        output = {
            "PipelineData": {
                "Value": {
                    "Int": {
                        "val": len(input["val"]),
                        "span": input["span"]
                    }
                }
            }
        }
        send_response(id, output)
    except:
        send_error(
            id,
            "Could not process input",
            call_info["call"]["head"]["span"]
        )
```
入力処理は、この`handle_call`関数によって行われる。ここでは、文字列が与えられたと仮定し（将来的にはこれをもっとロバストにして、そうでなければ意味のあるエラーを返すようにできるだろう）、与えられた文字列を取り出す。そこから文字列の長さを測定し、その長さに対応する新しい`Int`値を作成する。

最後に、与えられたのと同じアイテムを使い、ペイロードをこの新しいInt値に置き換えます。これは文字列と一緒に渡された`span`を再利用するためですが、これはオプションのステップです。代わりに新しいメタデータを作成し、それを渡すこともできます。

いくつかのヘルパーがあります：
```python
def send_response(id, response):
    msg = {
        "CallResponse": [id, response]
    }
    sys.stdout.writelines([json.dumps(msg)])
    sys.stdout.flush()
```
`send_response() `は、指定された ID とボディを持つ `CallResponse` をフォーマットして書き込む。
```python
def send_error(id, error_msg, span):
    error = {
        "Error": {
            "label": "Len Error",
            "msg": error_msg,
            "span": span,
        }
    }
    send_response(id, error)
```
`send_error()` は、エラー・レスポンスをフォーマットして送信します。
```python
import json
import sys
```
これらすべてを達成するためには数回のインポートが必要である。
```python
#!/usr/local/bin/python3
```
最後に、Pythonを実行しやすくするために、このファイルを実行可能にし（`chmod +x nu_plugin_len.py`のようなものを使用）、Pythonへのパスを先頭に追加します。このトリックはUnixベースのプラットフォームで動作します。Windowsの場合は、Pythonコードを起動する.exeか.batファイルを作成する必要があります。

Pythonを含む他の言語でNushellプラグインを実装する包括的な例については、[Python plugin](https://github.com/nushell/nushell/tree/main/crates/nu_plugin_python)を参照してください。

## Examples
## Resources
- [nu\_protocol - Rust](https://docs.rs/nu-protocol/latest/nu_protocol/index.html)
- [nu\_plugin - Rust](https://docs.rs/nu-plugin/0.94.2/nu_plugin/)
### Plugins
- [nu-completion-script - crates.io: Rust Package Registry](https://crates.io/crates/nu-completion-script)
- `cargo search nu_plugin`で検索できる