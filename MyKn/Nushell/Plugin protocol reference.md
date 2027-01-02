## [How Nu runs plugins](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#how-nu-runs-plugins)
Nu プラグインは nu_plugin_ で始まるファイル名の実行可能ファイルでなければならない。プラグインは2つのモードのいずれかで実行できます：

Stdio モード、これはサポートされていなければならない。プラグインはコマンドライン引数として --stdio を渡される。プラグインとのすべてのやりとりは、標準入力 (stdin) と標準出力 (stdout) で処理される。標準エラー(stderr)はリダイレクトされず、プラグインが直接メッセージを表示するために使用できる。

ローカルソケットモードがサポートされている可能性がある（LocalSocket機能で告知される）。プラグインは、最初のコマンドライン引数として-local-socketを渡され、次に通信に使用するUnixドメインソケットのパスまたはWindows名前付きパイプの名前を渡される。標準入力や標準出力のストリームはどれもリダイレクトされず、ユーザーの端末とのやりとりに使われる。詳細については、その機能固有のドキュメントを参照のこと。

その他のコマンドライン引数は、他の通信方法など、将来追加されるかもしれないオプションのために予約されています。このドキュメントで説明されているプロトコルをサポートするプラグインは、他の引数を拒否し、標準エラー出力に情報メッセージを出力する必要があります。

プラグインを生成した直後、Nuはプラグインがエンコーディング・タイプを送信することを期待します。現在、jsonとmsgpackの2種類のエンコーディングがサポートされています。希望するエンコーディング・タイプは、まず文字列の長さを1バイトの整数として送信し、次にエンコーディング・タイプの文字列を送信する必要があります。つまり、C言語ライクなエスケープ構文で、"˶x04json "または"˶x07msgpack "となります。このドキュメントでは、読みやすくするために JSON フォーマットを使用しますが、MessagePack フォーマットもほぼ同じです。各フォーマットの詳細については、「エンコード」のセクションを参照してください。

その後、Nu は希望するエンコーディングでメッセージを送信する。最初のメッセージは常に Hello です。プラグインは、互換性のある Nu のバージョンと、サポートされるプロトコルの機能を示す Hello メッセージを送信する必要があります。エンジンもまた、そのバージョンとサポートされているプロトコル機能を示す Hello メッセージを送信します。プラグインは、エンジンが提供する Nu バージョンとの互換性を確認することができますが、エンジンは、プラグインがサポートされていないと判断した場合、プラグインとの通信を終了します。プラグインは、Hello メッセージでエンジンがサポートしていることが確認されていない場合、サポートしているプロトコル機能を使用してはならない。Hello を送信する前に他のメッセージを送信することは許されない。

プラグインはその後、入力ストリームが閉じられるまでメッセージを受信し、応答しなければならない。

最初のハンドシェイク後の典型的なプラグインのやり取りは次のようになる：

エンジンはコールを送信する。コールには、レスポンスを識別するためのIDが含まれます。
コールの入力がストリームを指定した場合、エンジンはストリーム・メッセージを送信します。プラグインが応答を送信する前に、これらのメッセージを消費する必要はありません。
プラグインは、ステップ 1 と同じ ID を持つ CallResponse を送信します。
プラグインが応答で出力としてストリーム・データを指定した場合は、対応するストリーム ID を持つストリーム・メッセージを送信します。
プラグインは、さらなるプラグイン呼び出しに応答する必要があります。応答が受信される前に、エンジンが追加のプラグイン呼び出しを送信することがあります。各呼び出しを受信したら直ちに処理するか、一度に1つだけ処理して後で保持するかは、プラグイン次第です。どのような場合でも、応答を受信する前に別のプラグイン呼び出しを送信しても、エラーになることはありません。

プラグインは、呼び出しの実行中にエンジン呼び出しを送信して、エンジンに操作を要求することができる。エンジン・コールは呼び出しのコンテキスト内でのみ有効であり、それ以外の場合に送信することはできません。

エンジンは、これ以上プラグイン呼び出しを送信しないことを示す Goodbye メッセージをプラグインに送信できます。このメッセージを受信すると、プラグインはこれ以上プラグイン呼び出しを受け入れないことを選択でき、進行中のプラグイン呼び出しが終了した後に終了する必要があります。

## [`Hello`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#hello)
エンコーディング・タイプが決まったら、エンジンとプラグインの両方が、関連するバージョンとプロトコルのサポート情報を含むHelloメッセージを送信しなければならない。

|Field|Type|Usage|
|---|---|---|
|**protocol**|string|**Must** be `"nu-plugin"`.|
|**version**|string|The engine's version, or the target version of Nu that the plugin supports.|
|**features**|array|Protocol features supported by the plugin. Unrecognized elements **must** be ignored.|
受理されるためには、指定されたバージョンはエンジンのバージョンと互換性がなければならない。"x "の値が異なる場合、"0.x.y "と "x.y.z "は互換性がないとみなされる。

プラグインは、ここで指定されているよりも厳しい基準でエンジンのバージョンを拒否することができます。

例
```json
{
  "Hello": {
    "protocol": "nu-plugin",
    "version": "0.94.0",
    "features": []
  }
}
```
### [Features](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#features)
すべてのフィーチャーはマップであり、少なくともnameキーを含んでいなければならず、他のキーを含んでいてもよい。名前によって認識されない機能は無視されなければならず、エラーを引き起こしてはならない。プラグインは、自身が実装する機能のサポートのみをアドバタイズしなければならず、エンジンの Hello メッセージによってアドバタイズする機能を決定してはならない。

#### [`LocalSocket` feature](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#localsocket-feature)
この機能は、stdioの代わりにローカル・ソケット通信のサポートを宣伝するものである。

例
```json
{
  "name": "LocalSocket"
}
```
この機能をサポートするエンジンにローカル・ソケット通信がアドバタイズされると、エンジンは stdio 通信を停止し、-local-socket コマンドライン引数を指定してプラグインを再度起動します。2番目の引数には、Linux、Android、macOS、その他のUnixライクなオペレーティング・システムではUnixドメイン・ソケットへのパス、Windowsでは名前付きパイプの名前(∕∕パイプ・プレフィックスなし)を指定します。

いずれの場合も、プラグインは起動時にソケットへの2つの接続をこの順序で確立する：

入力ストリーム接続： エンジンからプラグインへのメッセージ送信に使用します。
出力ストリーム接続：プラグインからエンジンへメッセージを送信する。
これらの接続は、別々のスレッドによるストリームの所有権を容易にするために分離されています。これらの接続が両方とも確立されると、エンジンはソケットを削除し、それ以降の接続を受け付けません。

ローカルソケット通信の初期化に失敗すると、プラグインがローカルソケットをサポートしていても、エンジンは中断してプラグインを停止し、stdioモードで再スタートする。ローカル・ソケット・モードが正常に初期化され、プラグインが stdio の使用を許可されているかどうかは、EngineInterface::is_using_stdio()open in new window が Rust プラグインに対して false を返すことで確認できる。

## [Input messages](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#input-messages)
これらはエンジンからプラグインに送られるメッセージです。Hello と Stream メッセージも含まれます。

### [`Call`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#call)
このメッセージのボディは2タプル（配列）である：(id, call）です。エンジンは、プラグインの呼び出しごとに一意の ID を送信します。IDはCallResponseを送信するために必要です。

#### [`Signature` plugin call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#signature-plugin-call)
プラグインにコマンドシグネチャの送信を依頼する。引数は取りません。シグネチャまたはエラーを返す

例
```json
{
  "Call": [0, "Signature"]
}
```
#### [`Run` plugin call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#run-plugin-call)
プラグインにコマンドを実行するように指示する。引数は以下のマップ：

|Field|Type|Usage|
|---|---|---|
|**name**|string|The name of the command to run|
|**call**|[`EvaluatedCall`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#evaluatedcall)|Information about the invocation, including arguments|
|**input**|[`PipelineDataHeader`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#pipelinedataheader)|Pipeline input to the command|
EvaluatedCallはマップである：

|Field|Type|Usage|
|---|---|---|
|**head**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|The position of the beginning of the command execution.|
|**positional**|[`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value) array|Positional arguments.|
|**named**|2-tuple (string, [`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value) or null) array|Named arguments, such as switches.|
名前付き引数は常に長い名前で送られ、短い名前で送られることはない。
PipelineData または Error を返します。

例
```json
{
  "Call": [
    0,
    {
      "Run": {
        "name": "inc",
        "call": {
          "head": {
            "start": 40400,
            "end": 40403
          },
          "positional": [
            {
              "String": {
                "val": "0.1.2",
                "span": {
                  "start": 40407,
                  "end": 40415
                }
              }
            }
          ],
          "named": [
            [
              "major",
              {
                "Bool": {
                  "val": true,
                  "span": {
                    "start": 40404,
                    "end": 40406
                  }
                }
              }
            ]
          ]
        }
      }
    }
  ]
}
```
#### [`CustomValueOp` plugin call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#customvalueop-plugin-call)
プラグインから受け取ったカスタム値に対して処理を実行する。引数は2タプル（配列）です：(custom_value, op) です。

カスタム値はValueとしてではなく、typeフィールドを除いたPluginCustomValueとしてスパン形式で指定します。

##### [`ToBaseValue`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#tobasevalue)
カスタム値を代表するプレーンな値を返すか、それが不可能な場合はエラーを返す。この操作でカスタム値を返送することはできません。レスポンス・タイプは PipelineData または Error です。オペレーションがストリームを生成する場合、それは値に消費されます。

例
```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "version",
            "data": [0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0]
          },
          "span": {
            "start": 90,
            "end": 96
          }
        },
        "ToBaseValue"
      ]
    }
  ]
}
```
##### [`FollowPathInt`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#followpathint)
カスタム値のセル・パス ($custom_value.0 など) を数値でたどった結果を返します。これは、リストやテーブルのように振る舞うカスタム型で最もよく使われます。引数はスパン付きの符号なし整数です。レスポンス・タイプは PipelineData あるいは Error です。結果は別のカスタム値です。操作がストリームを生成する場合、それは値に消費されます。

例
```shell
$version.0
```

```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "version",
            "data": [0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0]
          },
          "span": {
            "start": 90,
            "end": 96
          }
        },
        {
          "FollowPathInt": {
            "item": 0,
            "span": {
              "start": 320,
              "end": 321
            }
          }
        }
      ]
    }
  ]
}
```
##### [`FollowPathString`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#followpathstring)
文字列セルパス ($custom_value.field など) をカスタム値でたどった結果を返します。これは、リストやテーブルのように振る舞うカスタム・タイプで最もよく使われます。引数はスパン文字列です。レスポンス・タイプは PipelineData あるいは Error です。結果は別のカスタム値です。操作がストリームを生成する場合、それは値に消費されます。

例
```shell
$version.field
```

```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "version",
            "data": [0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0]
          },
          "span": {
            "start": 90,
            "end": 96
          }
        },
        {
          "FollowPathString": {
            "item": "field",
            "span": {
              "start": 320,
              "end": 326
            }
          }
        }
      ]
    }
  ]
}
```
##### [`PartialCmp`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#partialcmp)
カスタム値と別の値を比較し、もしあれば、使用すべき順序を返します。引数の型はValueで、同じカスタム値の型だけでなく、どのような値でもかまいません。レスポンスタイプはOrderingである。エラーも返されるかもしれませんが、現在のところ、エラーがユーザーに表示されることはほとんどありません - エンジンは{"Ordering": null}を送ったかのように動作します。

例（2つのバージョンのカスタム値を比較する）
```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "version",
            "data": [0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0]
          },
          "span": {
            "start": 90,
            "end": 96
          }
        },
        {
          "PartialCmp": {
            "Custom": {
              "val": {
                "type": "PluginCustomValue",
                "name": "version",
                "data": [0, 0, 0, 0, 1, 0, 0, 0, 3, 0, 0, 0]
              },
              "span": {
                "start": 560,
                "end": 566
              }
            }
          }
        }
      ]
    }
  ]
}
```
##### [`Operation`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#operation)
このカスタム値に対する演算子を別の値で評価した結果を返します。ここで、operator はスパンされた Operator であり、value は任意の値です。レスポンス・タイプは、PipelineData または Error です。結果には、別のカスタム値を指定できます。操作がストリームを生成する場合、それは値に消費されます。

例
```shell
$version + 7
```

```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "version",
            "data": [0, 0, 0, 0, 1, 0, 0, 0, 2, 0, 0, 0]
          },
          "span": {
            "start": 90,
            "end": 96
          }
        },
        {
          "Operation": [
            {
              "item": {
                "Math": "Plus"
              },
              "span": {
                "start": 180,
                "end": 181
              }
            },
            {
              "Int": {
                "val": 7,
                "span": {
                  "start": 183,
                  "end": 184
                }
              }
            }
          ]
        }
      ]
    }
  ]
}
```
##### [`Dropped`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#dropped)
このopは、notify_on_dropがtrueに設定されたPluginCustomValueがエンジンでドロップされたこと、つまり、そのすべてのコピーがスコープ外になったことをプラグインに通知するために使用されます。どのような状況でこれが送信されるかの詳細については、プラグインリファレンスのドロップ通知のセクションを参照してください。レスポンスタイプは Empty pipeline data または Error です。

例
```json
{
  "Call": [
    0,
    {
      "CustomValueOp": [
        {
          "item": {
            "name": "handle",
            "data": [78, 60],
            "notify_on_drop": true
          },
          "span": {
            "start": 1820,
            "end": 1835
          }
        },
        "Dropped"
      ]
    }
  ]
}
```
### [`EngineCallResponse`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#enginecallresponse)
プラグインによるエンジン呼び出しに対する応答。引数は2タプル（配列）です：(engine_call_id, engine_call) です。

engine_call_idは、応答するエンジン・コールが元々含んでいたのと同じ番号を指します。プラグインは、エンジン・コールごとに一意のIDを送信する必要があります。CallResponse と同様に、レスポンスには複数のタイプがあります：

#### [`Error` engine call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#error-engine-call-response)
失敗の結果。LabeledError を含む。

例
```json
{
  "EngineCallResponse": [
    0,
    {
      "Error": {
        "LabeledError": {
          "msg": "The connection closed.",
          "labels": [],
          "code": null,
          "url": null,
          "help": null,
          "inner": []
        }
      }
    }
  ]
}
```
#### [`PipelineData` engine call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#pipelinedata-engine-call-response)
Nu 値またはストリームで成功した結果。ボディは PipelineDataHeader です。

例：
```json
{
  "EngineCallResponse": [
    0,
    {
      "ListStream": {
        "id": 23,
        "span": {
          "start": 8081,
          "end": 8087
        }
      }
    }
  ]
}
```
#### [`Config` engine call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#config-engine-call-response)
コンフィグ・エンジン呼び出しの成功結果。ボディは Config.

例
```json
{
  "EngineCallResponse": [
    0,
    {
      "Config": {
        "external_completer": null,
        "filesize_metric": true,
        "table_mode": "Rounded",
        "table_move_header": false,
        ...
      }
    }
  ]
}
```
コンフィグのオブジェクトは大きく、常に変化するため、この例は省略されている。
#### [`ValueMap` engine call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#valuemap-engine-call-response)
GetEnvVars エンジン・コールなど、プレーン・マップを生成するエンジン・コールの成功結果。本体は、文字列から値へのマップです。

例
```json
{
  "EngineCallResponse": [
    0,
    {
      "ValueMap": {
        "FOO": {
          "String": {
            "val": "bar",
            "span": {
              "start": 2020,
              "end": 2024
            }
          }
        }
      }
    }
  ]
}
```

### [`Goodbye`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#goodbye)
これ以上のプラグイン呼び出しが期待されないこと、進行中のプラグイン呼び出しの処理が終わり次第プラグインを終了することを示す。

このメッセージはマップではなく、引数を取らない単なる文字列です。

例
```json
"Goodbye"
```

## [Output messages](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#output-messages)
これらはプラグインからエンジンに送信されるメッセージです。Hello と Stream メッセージも含まれます。

### [`CallResponse`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#callresponse)
#### [`Error` plugin call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#error-plugin-call-response)
リクエストを処理しようとしてエラーが発生した。ボディはLabeledErrorです。

スクリプトのどこに問題があるのかをユーザーに知らせるために、可能な限りラベル付きメッセージを提供することが強く推奨される。使用できる値からより適切なspanがない場合、EvaluatedCallからのheadは良い予備です。

例
```json
{
  "CallResponse": [
    0,
    {
      "Error": {
        "msg": "A really bad error occurred",
        "labels": [
          {
            "text": "I don't know, but it's over nine thousand!",
            "span": {
              "start": 9001,
              "end": 9007
            }
          }
        ],
        "code": "my_plugin::bad::really_bad",
        "url": "https://example.org/my_plugin/error/bad/really_bad.html",
        "help": "you can solve this by not doing the bad thing",
        "inner": [
          {
            "msg": "The bad thing"
          }
        ]
      }
    }
  ]
}
```
#### [`Signature` plugin call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#signature-plugin-call-response)
Signatureプラグインの呼び出しに対する正常な応答。ボディはシグネチャの配列である open in new window.

例
```json
{
  "CallResponse": [
    0,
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
  ]
}
```
#### [`Ordering` plugin call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#ordering-plugin-call-response)
PartialCmp カスタム値 op に対する成功応答。比較可能な場合は ordering、比較できない場合は null を返します。

例
```json
{
  "CallResponse": [
    0,
    {
      "Ordering": "Less"
    }
  ]
}
```
比較できない値の例：
```json
{
  "CallResponse": [
    0,
    {
      "Ordering": null
    }
  ]
}
```
#### [`PipelineData` plugin call response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#pipelinedata-plugin-call-response)
Nu 値またはストリームで成功した結果。ボディは PipelineDataHeader です。

例：
```json
{
  "CallResponse": [
    0,
    {
      "Value": {
        "Int": {
          "val": 42,
          "span": {
            "start": 12,
            "end": 14
          }
        }
      }
    }
  ]
}
```
### [`EngineCall`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#enginecall)
プラグインは、呼び出しの実行中にエンジン呼び出しを行うことができます。本体は以下のキーを持つマップである：
|ld|Type|Usage|
|---|---|---|
|**context**|integer|The ID of the [call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#call) that this engine call relates to.|
|**id**|integer|A unique ID for this engine call, in order to send the [response](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#enginecallresponse).|
|**call**|`EngineCall`|One of the options described below.|
コンテキストは、現在2つの状態のいずれかにある、受信した呼のIDでなければな らない：

応答はまだ送信されていない。
応答にはストリームデータ(つまり、ListStreamまたはByteStream)が含まれてお り、応答によって開始されたストリームの少なくとも1つが、まだデータを送 信している(つまり、Endが送信されていない)。
応答が完全に送信され、ストリームが終了すると、その呼び出しのコンテキストは使用できなくなります。

エンジン呼び出しIDは、プラグインの有効期間中一意でなければならず、プラグインが行うすべてのエンジン呼び出しにわたって、順次増加する番号にすることが推奨される。レスポンスにはIDのみが含まれる。
#### [`GetConfig` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getconfig-engine-call)
Nushell エンジンの設定を取得します。成功すると Config レスポンスを返します。

例
```json
{
  "EngineCall": {
    "context": 0,
    "id": 0,
    "call": "GetConfig"
  }
}
```
#### [`GetPluginConfig` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getpluginconfig-engine-call)
プラグインの設定を、$env.config.plugins.NAME (存在する場合) のセクションから取得します。成功した場合は PipelineData レスポンスを返します。 PipelineData レスポンスには Value が含まれるか、 あるいはプラグインの設定が存在しない場合は Empty となります。

プラグインの設定がクロージャとして指定されていた場合、エンジンはそのクロージャを評価し、結果を返します。

例
```json
{
  "EngineCall": {
    "context": 3,
    "id": 8,
    "call": "GetPluginConfig"
  }
}
```
#### [`GetEnvVar` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getenvvar-engine-call)\
呼び出し元のスコープから環境変数を取得します。成功した場合は PipelineData レスポンスを返します。PipelineData レスポンスには Value が含まれるか、環境変数が存在しない場合は Empty が含まれます。

例
```json
{
  "EngineCall": {
    "context": 7,
    "id": 41,
    "call": {
      "GetEnvVar": "PATH"
    }
  }
}
```
#### [`GetEnvVars` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getenvvars-engine-call)
呼び出し元のスコープからすべての環境変数を取得します。成功した場合は、スコープ内のすべての環境変数を含む ValueMap レスポンスを返します。

例
```json
{
  "EngineCall": {
    "context": 9,
    "id": 72,
    "call": "GetEnvVars"
  }
}
```
#### [`GetCurrentDir` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getcurrentdir-engine-call)
呼び出し元のスコープ内の現在のディレクトリパスを取得します。これは、成功すると常に絶対パスを文字列として返します。値レスポンスに含まれるスパンは、有用である可能性は低く、ゼロである可能性があります。

例
```json
{
  "EngineCall": {
    "context": 7,
    "id": 40,
    "call": "GetCurrentDir"
  }
}
```
#### [`AddEnvVar` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#addenvvar-engine-call)
呼び出し元のスコープに環境変数を設定する。環境変数は、プラグイン呼び出しの応答が送信される前に呼び出された場合にのみ、呼び出し元のスコープに伝搬されます。いずれにせよ、同じコンテキスト内で行われる他のエンジン呼び出しに伝搬されます。引数は（name, value）の2タプルです。成功した場合のレスポンス・タイプは Empty pipeline data です。

例
```json
{
  "EngineCall": {
    "context": 7,
    "id": 42,
    "call": {
      "AddEnvVar": [
        "FOO",
        {
          "String": {
            "val": "bar",
            "span": {
              "start": 2020,
              "end": 2024
            }
          }
        }
      ]
    }
  }
}
```
#### [`GetHelp` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#gethelp-engine-call)
現在のコマンドの完全な書式のヘルプテキストを取得する。これは、特定の機能を実装するのではなく、サブコマンドを列挙するだけのトップレベルコマンドを実装する際に役立ちます。成功時のレスポンスは、常に文字列を含むValueパイプラインデータです。

例
```json
{
  "EngineCall": {
    "context": 1,
    "id": 2,
    "call": "GetHelp"
  }
}
```
#### [`EnterForeground` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#enterforeground-engine-call)
オペレーティングシステムが定義した方法で、端末に直接アクセスするためにプラグインをフォアグラウンドグループに移動する。これは、例えばターミナルUIを実装するために、プラグインがrawモードでターミナルを駆動する場合に呼び出されるべきである。この場合、プラグインをローカルソケットモードで実行する必要がある。

プラグインが何もする必要がない場合、この呼び出しは成功時に Empty pipeline データで応答する。Unixライクなオペレーティングシステムでは、応答がValueパイプラインデータの場合、プラグインがフォアグラウンドになるためにsetpgid()を使用して参加しなければならないプロセスグループIDであるIntが含まれる。

プラグインがすでにフォアグラウンドにある場合、この呼び出しはエラーで失敗する。

プラグインは、フォアグラウンドにいる必要がなくなったら LeaveForeground を呼び出す必要があります。プラグイン呼び出しがストリームを返す場合でも、プラグイン呼び出しの応答を受け取ると、プラグインは自動的にフォアグラウンドから削除されることに注意してください。

例
```json
{
  "EngineCall": {
    "context": 0,
    "id": 0,
    "call": "EnterForeground"
  }
}
```
#### [`LeaveForeground` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#leaveforeground-engine-call)
EnterForegroundで設定された状態をリセットする。

プラグインが EnterForeground の応答によってプロセスグループを変更するように要求されていた場合、プラグインは通常それ自身のプロセスグループにあるので、setpgid(0) を呼び出してその状態もリセットする必要がある。

この呼び出しは、成功すると Empty pipeline データで応答する。

例
```json
{
  "EngineCall": {
    "context": 0,
    "id": 0,
    "call": "LeaveForeground"
  }
}
```
#### [`GetSpanContents` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#getspancontents-engine-call)
エンジンから Span の内容を取得します。これは、値を生成したソース コードを表示するために使用できます。引数は Span です。結果は有効な UTF-8 であることが保証されないため、成功時の応答は Binary 値を含む Value パイプライン データです。

例
```json
{
  "EngineCall": {
    "id": 72,
    "call": {
      "GetSpanContents": {
        "start": 38881,
        "end": 39007
      }
    }
  }
}
```
#### [`EvalClosure` engine call](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#evalclosure-engine-call)
評価対象のエンジンにクロージャと引数を渡します。クロージャの出力(ストリームでもよい)が成功すれば PipelineData 応答を返します。

|Field|Type|Usage|
|---|---|---|
|**closure**|spanned [`Closure`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#closure)|The closure to call, generally from a [`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value).|
|**positional**|[`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value) array|Positional arguments for the closure.|
|**input**|[`PipelineDataHeader`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#pipelinedataheader)|Input for the closure.|
|**redirect_stdout**|boolean|Whether to redirect stdout if the closure ends in an external command.|
|**redirect_stderr**|boolean|Whether to redirect stderr if the closure ends in an external command.|
つまり、クロージャは{"Closure": ...}で囲まれていない。

例
```json
{
  "EngineCall": {
    "context": 7,
    "id": 40,
    "call": {
      "EvalClosure": {
        "closure": {
          "item": {
            "block_id": 72,
            "captures": []
          },
          "span": {
            "start": 780,
            "end": 812
          }
        },
        "positional": [
          {
            "Int": {
              "val": 7,
              "span": {
                "start": 3080,
                "end": 3081
              }
            }
          }
        ],
        "input": "Empty",
        "redirect_stdout": true,
        "redirect_stderr": false
      }
    }
  }
}
```
### [`Option`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#option)
エンジンがプラグインをどのように扱うかに影響するオプションを設定します。このメッセージに対するレスポンスは期待できません。
#### [`GcDisabled` option](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#gcdisabled-option)
プラグインが自動的にガベージコレクションされないようにするにはtrueを、再び有効にするにはfalseを設定します。

例
```json
{
  "Option": {
    "GcDisabled": true
  }
}
```
## [Stream messages](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#stream-messages)
ストリームは、プラグインとエンジンの両方から送信することができる。ストリームを送信するエージェントはプロデューサーと呼ばれ、ストリームを受信するエージェントはコンシューマーと呼ばれます。

すべてのストリーム・メッセージはストリームIDを参照します。この識別子はゼロから始まる整数であり、プロデューサが、ストリームが何に使用されるかを記述したメッセージで指定する。プロデューサーは、以前に一度使用した識別子を再利用すべきではない。最も明白な実装は、シーケンシャルであり、各新規ストリームはインクリメント された番号を取得する。ストリームIDは、プラグインとエンジンの両方で完全に一意である必要はない。

### [`Data`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#data)
このメッセージはプロデューサーからコンシューマーに送られる。ボディは(id, data)の2タプル(配列)です。

dataは、リストストリームの場合はListマップ、生のストリームの場合はRawで、ボディはバイトバッファを持つOkマップか、LabeledErrorを持つErrマップです。

例
```json
{
  "Data": [
    0,
    {
      "List": {
        "String": {
          "val": "Hello, world!",
          "span": {
            "start": 40000,
            "end": 40015
          }
        }
      }
    }
  ]
}
```

```json
{
  "Data": [
    0,
    {
      "Raw": {
        "Ok": [72, 101, 108, 108, 111, 44, 32, 119, 111, 114, 108, 100, 33]
      }
    }
  ]
}
```

```json
{
  "Data": [
    0,
    {
      "Raw": {
        "Err": {
          "IOError": {
            "msg": "disconnected"
          }
        }
      }
    }
  ]
}
```
### [`End`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#end)
このメッセージはプロデューサーからコンシューマーに送られる。ボディは単一の値、idである。

プロデューサによってストリームの最後に送信されなければならない。プロデューサは、ストリームの終了後、それ以上Dataメッセージを送信してはならない。

コンシューマは、コンシューマがストリームをドロップすることを選択したためにストリームが終了しない限り、応答としてDropを送信しなければならない。

例
```json
{
  "End": 0
}
```
### [`Ack`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#ack)
このメッセージはコンシューマーからプロデューサーに送られる。ボディは単一の値、idである。

各Dataメッセージの返信としてコンシューマから送られ、コンシューマがそのメッセー ジの処理を終了したことを示す。Ackはフロー制御に使用される。コンシューマーがストリームをすぐに処理する必要がない場合、または処理に追いつくのが困難な場合、コンシューマーは、さらにDataを処理する準備ができるまで、Ackメッセージを送信すべきではない。

例
```json
{
  "Ack": 0
}
```
### [`Drop`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#drop)
このメッセージはコンシューマーからプロデューサーに送られる。ボディは単一の値、idです。

コンシューマが、ストリームからのさらなるメッセージに関心がないことを示すために送信する。Dropを受け取った後、プロデューサは追加のDataメッセージを送ることができるが、できるだけ早くメッセージの送信を停止し、ストリームを終了するように努力すべきである。

Endがすでに受信されていない限り、コンシューマはDropの後に送られたDataメッセージをエラーとみなすべきではない。

プロデューサーがストリームを終了したためにストリームが終了しない限り、プロ デューサーは応答としてEndを送らなければならない。

例
```json
{
  "Drop": 0
}
```
## [Encoding](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#encoding)
### [JSON](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#json)
JSONエンコーディングは、メッセージをJSONオブジェクトとして定義します。セパレーターやパディングは必要ありません。メッセージ・オブジェクト内の空白も、メッセージ間の空白も、改行を含めて許されます。

すべてのメッセージは改行で終わり、不必要な空白や改行はメッセージの中に含まれません。プラグインがエンジンからの入力をパースする際に、受け取った行をそれぞれ別のメッセージとしてパースすることが明示的にサポートされています。

バイト配列は、各バイトを表す数値のプレーンな JSON 配列としてエンコードされます。これは非効率ですが、移植性は最大です。

特に、バイトストリームがプラグインの一般的な入出力となることが予想される場合、パフォーマンスが望まれるのであれば、可能な限り MessagePack を優先すべきです。

### [MessagePack](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#messagepack)
MessagePackopen in new windowは、JSONによく似たデータモデルを持つ、マシン・ファーストのバイナリ・エンコーディング・フォーマットである。メッセージはマップとしてエンコードされる。メッセージ間のセパレータはなく、パディング文字も受け付けない。

ほとんどのメッセージはJSONと同じようにエンコードされる。例えば、JSONのHelloメッセージは以下のようになる：
```json
{
  "Hello": {
    "protocol": "nu-plugin",
    "version": "0.94.0",
    "features": []
  }
}
```
はMessagePack形式でエンコードされる：
```text
81                   // map, one element
  a5 "Hello"         // 5-character string
  83                 // map, three elements
    a8 "protocol"    // 8-character string
    a9 "nu-plugin"   // 9-character string
    a7 "version"     // 7-character string
    a6 "0.94.0"      // 6-character string
    a8 "features"    // 8-character string
    90               // array, zero elements
```
(可読性のために逐語的なバイト列を引用、印字不可能なバイトは16進数)

バイト配列は MessagePack のネイティブバイト配列でエンコードされます。一般的に、MessagePack エンコーディングは JSON よりもはるかに効率的であり、パフォーマンスが重要で MessagePack が利用可能なプラグインでは最初の選択肢となるはずです。

## [Value types](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value-types)
Rust ドキュメント新しいウィンドウで開く

Value 列挙型は、Nu.Rust で使用されるすべての構造化データを記述します。

例
```json
{
  "Int": {
    "val": 5,
    "span": {
      "start": 90960,
      "end": 90963
    }
  }
}
```
### [`Bool`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#bool)
ブール値。

|Field|Type|
|---|---|
|**val**|boolean|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
true
```

```json
{
  "Bool": {
    "val": true,
    "span": {
      "start": 4040,
      "end": 4044
    }
  }
}
```
### [`Int`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#int)
64ビットの符号付き整数。

|Field|Type|
|---|---|
|**val**|integer|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
-2
```

```json
{
  "Int": {
    "val": -2,
    "span": {
      "start": 4040,
      "end": 4042
    }
  }
}
```
### [`Float`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#float)
64ビット（倍精度）浮動小数点数。

|Field|Type|
|---|---|
|**val**|double|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
36.4
```

```json
{
  "Float": {
    "val": 36.4,
    "span": {
      "start": 8040,
      "end": 8044
    }
  }
}
```
### [`Filesize`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#filesize)
バイト数。内部的にはバイト数を表す64ビットの符号付き整数。これは、32.4MiBなど、より人間的な大きさでユーザーに表示される。

|Field|Type|
|---|---|
|**val**|integer|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
32.4MiB
```

```json
{
  "Filesize": {
    "val": 33973248,
    "span": {
      "start": 7740,
      "end": 7747
    }
  }
}
```
### [`Duration`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#duration)
内部的にはナノ秒数を表す64ビットの符号付き整数。例えば、8sec 375ms 604μs 528nsのように。

|Field|Type|
|---|---|
|**val**|integer|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
8375604528ns
```

```json
{
  "Duration": {
    "val": 8375604528,
    "span": {
      "start": 181462,
      "end": 181465
    }
  }
}
```

### [`Date`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#date)
[RFC 3339](https://www.rfc-editor.org/rfc/rfc3339)形式で表される、タイムゾーンを含む日付/時刻値。これはロケールに従ってユーザーに表示される。

|Field|Type|
|---|---|
|**val**|string|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
1996-12-19T16:39:57-08:00
```

```json
{
  "Date": {
    "val": "1996-12-19T16:39:57-08:00",
    "span": {
      "start": 181525,
      "end": 181528
    }
  }
}
```
### [`Range`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#range)
値の範囲。

|Field|Type|
|---|---|
|**val**|`Range`|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
RangeにはIntRangeとFloatRangeの2種類がある：

#### [`IntRange`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#intrange)

|Field|Type|
| --------- | --------------- |
| **start** | integer         |
| **step**  | integer         |
| **end**   | `Bound` integer |
例
```shell
0..
```

```json
{
  "Range": {
    "val": {
      "IntRange": {
        "start": 0,
        "step": 1,
        "end": "Unbounded"
      }
    },
    "span": {
      "start": 1380,
      "end": 1383
    }
  }
}
```

```shell
7..10
```

```json
{
  "Range": {
    "val": {
      "IntRange": {
        "start": 7,
        "step": 1,
        "end": { "Included": 10 }
      }
    },
    "span": {
      "start": 1380,
      "end": 1385
    }
  }
}
```

```shell
7..<10
```

```json
{
  "Range": {
    "val": {
      "IntRange": {
        "start": 7,
        "step": 1,
        "end": { "Excluded": 10 }
      }
    },
    "span": {
      "start": 1380,
      "end": 1386
    }
  }
}
```

```shell
0..64..128
```

```json
{
  "Range": {
    "val": {
      "IntRange": {
        "start": 0,
        "step": 64,
        "end": { "Included": 128 }
      }
    },
    "span": {
      "start": 1380,
      "end": 1390
    }
  }
}
```
#### [`FloatRange`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#floatrange)
IntRange と同じだが、代わりに浮動小数点数。

|Field|Type|
|---|---|
|**start**|double|
|**step**|double|
|**end**|`Bound` double|
例
```shell
7.5..10.5
```

```json
{
  "Range": {
    "val": {
      "FloatRange": {
        "start": 7.5,
        "step": 1,
        "end": { "Included": 10.5 }
      }
    },
    "span": {
      "start": 1380,
      "end": 1389
    }
  }
}
```
### [`String`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#string)
UTF-8の文字列。

|Field|Type|
|---|---|
|**val**|string|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
"Hello, nu!"
```

```json
{
  "String": {
    "val": "Hello, nu!",
    "span": {
      "start": 8990,
      "end": 9002
    }
  }
}
```
### [`Glob`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#glob)
ファイルシステム・グロブは、ワイルドカードの展開によって複数のファイルまたはディレクトリを選択する。

no_expandがtrueの場合、ワイルドカードの展開は無効になり、リテラル・パスとしてのみ動作する。

|Field|Type|
|---|---|
|**val**|string|
|**no_expand**|boolean|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
"src/**/*.rs" | into glob
```

```json
{
  "Glob": {
    "val": "src/**/*.rs",
    "no_expand": false,
    "span": {
      "start": 9400,
      "end": 9413
    }
  }
}
```
### [`Record`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#record)
連想キー・バリュー・マップ。レコードがリストに含まれる場合、これはテーブルとしてレンダリングされる。キーは常に文字列ですが、値はどのような型でもかまいません。

|Field|Type|
|---|---|
|**val**|map: string ⇒ [`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value)|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
{foo: 5, bar: "hello nushell"}
```

```json
{
  "Record": {
    "val": {
      "foo": {
        "Int": {
          "val": 42,
          "span": {
            "start": 659813,
            "end": 659814
          }
        }
      },
      "bar": {
        "String": {
          "val": "hello nushell",
          "span": {
            "start": 659821,
            "end": 659836
          }
        }
      }
    },
    "span": {
      "start": 659807,
      "end": 659837
    }
  }
}
```
### [`List`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#list)
任意の型の値のリスト。

| Field    | Type                                                                                          |
| -------- | --------------------------------------------------------------------------------------------- |
| **vals** | [`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value) array |
| **span** | [`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)         |
例
```shell
[1, 2, foo, bar]
```

```json
{
  "List": {
    "vals": [
      {
        "Int": {
          "val": 1,
          "span": {
            "start": 659951,
            "end": 659952
          }
        }
      },
      {
        "Int": {
          "val": 2,
          "span": {
            "start": 659954,
            "end": 659955
          }
        }
      },
      {
        "String": {
          "val": "foo",
          "span": {
            "start": 659957,
            "end": 659960
          }
        }
      },
      {
        "String": {
          "val": "bar",
          "span": {
            "start": 659962,
            "end": 659965
          }
        }
      }
    ],
    "span": {
      "start": 659950,
      "end": 659966
    }
  }
}
```
### [`Block`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#block)
キャプチャされた変数を含まない、解析されたNushellコードのブロックへの参照。

|Field|Type|
|---|---|
|**val**|unsigned integer (block id)|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```json
{
  "Block": {
    "val": 44500,
    "span": {
      "start": 59400,
      "end": 59480
    }
  }
}
```
### [`Closure`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#closure)
Nushellコードの解析済みブロックへの参照で、変数はスコープから取り込まれる。

|Field|Type|
|---|---|
|**val**|`Closure`|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
Closureとは次のように定義される：

|Field|Type|
|---|---|
|**block_id**|unsigned integer|
|**captures**|array of pairs (unsigned integer `var_id`, [`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value))|
プラグインはクロージャの内容を検査しようとしては**いけません**。これはEvalClosureエンジン呼び出しの引数としてのみ使用することを推奨します。クロージャの正確な表現は、すべてのキャプチャのシリアライズを避けるために、将来変更される可能性があります。
例
```shell
let foo = "bar"
{ || $foo }
```

```json
{
  "Closure": {
    "val": {
      "block_id": 1965,
      "captures": [
        [
          862,
          {
            "String": {
              "val": "bar",
              "span": {
                "start": 660030,
                "end": 660041
              }
            }
          }
        ]
      ]
    },
    "span": {
      "start": 660030,
      "end": 660041
    }
  }
}
```
### [`Nothing`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#nothing)
Nushellではnullで表される値の不在。

|Field|Type|
|---|---|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
null
```

```json
{
  "Nothing": {
    "span": {
      "start": 64550,
      "end": 64554
    }
  }
}
```
### [`Error`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#error)
値の中に含まれるエラー。この値を操作しようとすると、エラーが転送される可能性が高い。プラグインを書く場合、エラー値は通常、遭遇したときにコマンドからエラーを返すことで処理されるべきです。

|Field|Type|
|---|---|
|**val**|[`LabeledError`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#labelederror)|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
例
```shell
error make {
  msg: "foo"
  label: {
    text: "bar"
    span: {
      start: 0
      end: 0
    }
  }
}
```

```json
{
  "Error": {
    "val": {
      "msg": "foo",
      "labels": [
        {
          "text": "bar",
          "span": {
            "start": 0,
            "end": 0
          }
        }
      ],
      "code": null,
      "url": null,
      "help": null,
      "inner": []
    }
  }
}
```
### [`Binary`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#binary)
生のバイトの配列。これは、UTF-8 として有効でないデータを検出した際に返されることがありますが、 バイナリやバイナリリテラルで作成することもできます。

|Field|Type|
|---|---|
|**val**|byte array|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
JSONとMessagePackでは、バイト配列のエンコーディングが異なることに注意。前者は数値の配列を使うが、後者はネイティブのバイト配列サポートを使う。

例
```shell
0x[aa bb cc dd]
```

```json
{
  "Binary": {
    "val": [170, 187, 204, 221],
    "span": {
      "start": 659637,
      "end": 659652
    }
  }
}
```
### [`CellPath`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#cellpath)
リスト、レコード、テーブルのサブフィールドへのパスを表します。

|Field|Type|
|---|---|
|**val**|`CellPath`|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
`CellPath`は次のように定義される：

|Field|Type|
|---|---|
|**members**|`PathMember`|
PathMemberにはStringとIntの2種類があり、どちらも以下のフィールドを持つ：

|Field|Type|
|---|---|
|**val**|string / unsigned integer|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|
|**optional**|boolean|
オプションのパス・メンバーは、アクセスできなくてもエラーにはなりません。

例
```shell
foo.0?.bar
# [foo {value: 0, optional: true} bar] | into cell-path
```

```json
{
  "CellPath": {
    "val": {
      "members": [
        {
          "String": {
            "val": "foo",
            "span": {
              "start": 659835,
              "end": 659838
            },
            "optional": false
          }
        },
        {
          "Int": {
            "val": 0,
            "span": {
              "start": 659847,
              "end": 659848
            },
            "optional": true
          }
        },
        {
          "String": {
            "val": "bar",
            "span": {
              "start": 659866,
              "end": 659869
            },
            "optional": false
          }
        }
      ]
    },
    "span": {
      "start": 659873,
      "end": 659887
    }
  }
}
```
### [`Custom`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#custom)
nushell の基本型をカスタム機能で拡張したデータ型を表す。プラグインはカスタム値を使用して、セルパスによるインデックス付け、演算子による演算、プラグイン定義の方法による比較が可能なネイティブライクなデータ型を実装できます。

プラグインのカスタム値には、以下のコンテンツ マップのみを含めることができます：

|Field|Type|Usage|
|---|---|---|
|**type**|string|**Must** be `"PluginCustomValue"`.|
|**name**|string|The human-readable name of the custom value emitted by the plugin.|
|**data**|byte array|Plugin-defined representation of the custom value.|
|**notify_on_drop**|boolean|Enable [drop notification](https://www.nushell.sh/contributor-book/plugins.html#drop-notification). Default `false` if not present.|
のプラグインには、そのプラグインが以前に発行したカスタム値のみが送信されます。他のプラグインからのカスタム値や、Nuエンジン自体で使用されているカスタム値は、プラグインに送信することも、プラグインから送信することも許可されていません。

notify_on_dropはオプションのフィールドで、falseの場合はバイト数を節約するために省略する必要があります。これが実装に不都合な場合、"notify_on_drop": false はまだ有効ですが、これを含めない方が好ましいです。

例
```json
{
  "Custom": {
    "val": {
      "type": "PluginCustomValue",
      "name": "database",
      "data": [36, 190, 127, 40, 12, 3, 46, 83],
      "notify_on_drop": true
    },
    "span": {
      "start": 320,
      "end": 340
    }
  }
}
```

## [Embedded Nu types](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#embedded-nu-types)
プロトコル内で使用されるいくつかの型は、Nuのソースコードの他の場所、特にnu-protocolopen in new window crateから来たものである。

Rust enum は通常、serdeopen in new window のデフォルト形式でエンコードされます：
```js
"Variant"             // Variant
{ "Variant": value }  // Variant(value)
{ "Variant": [a, b] } // Variant(a, b)
{
  "Variant": {
    "one": 1,
    "two": 2
  }
}                     // Variant { one: 1, two: 2 }
```
構造体は、構造体名を除いたフィールドのマップとしてエンコードされる。
### [`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)\
[詳細](https://docs.rs/nu-protocol/latest/nu_protocol/span/struct.Span.html).
エンジンのメモリ内のコード領域を記述します。主に、エラーの原因となった値がどこから来たのかというコンテキストを持つ診断エラーメッセージをユーザーに提供するために使用されます。

|Field|Type|Usage|
|---|---|---|
|**start**|integer|The index of the first character referenced.|
|**end**|integer|The index after the last character referenced.|
### [`PipelineDataHeader`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#pipelinedataheader)
単一の値、またはストリームの先頭を表す。

|Variant|Usage|
|---|---|
|[`Empty`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#empty-header-variant)|No values produced; an empty stream.|
|[`Value`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value-header-variant)|A single value|
|[`ListStream`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#liststream-header-variant)|Specify a list stream that will be sent.|
|[`ByteStream`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#bytestream-header-variant)|Specify a byte stream that will be sent.|
#### [`Empty` header variant](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#empty-header-variant)
空のストリーム。何も送信されない。識別子はなく、これはNothing値と同じである。

この表現は以下の文字列である：
```json
"Empty"
```
#### [`Value` header variant](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#value-header-variant)
単一の値。ストリームを開始しないため、識別子はありません。値を含む。

例：
```json
{
  "Value": {
    "Int": {
      "val": 2,
      "span": {
        "start": 9090,
        "end": 9093
      }
    }
  }
}
```
#### [`ListStream` header variant](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#liststream-header-variant)
リストストリームを開始する。参照された ID を持つ List バリアントの Data メッセージを期待する。

ListStreamInfo、マップを含む：

|Field|Type|Usage|
|---|---|---|
|**id**|integer|The stream identifier|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|The source code reference that caused the stream.|

例
```json
{
  "ListStream": {
    "id": 2,
    "span": {
      "start": 33911,
      "end": 33942
    }
  }
}
```
#### [`ByteStream` header variant](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#bytestream-header-variant)
バイトストリームを開始する。参照されたIDのRaw variantのDataメッセージを期待する。

|Field|Type|Usage|
|---|---|---|
|**id**|integer|The stream identifier|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|The source code reference that caused the stream.|
|**type**|[`ByteStreamType`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#bytestreamtype)|The expected type of the stream.|
バイト・ストリームは、以下の3つの文字列のいずれかを持つタイプ・フィールドを持つ：

|`type`|Meaning|
|---|---|
|`"Binary"`|The stream contains binary data of unknown encoding, and should be treated as a `binary` value.|
|`"String"`|The stream contains text data that is valid UTF-8, and should be treated as a `string` value.|
|`"Unknown"`|The type of the byte stream is unknown and should be inferred depending on whether its contents can be decoded as valid UTF-8 or not.|
Unknown型は、外部コマンドの出力が文字列やバイナリに渡され、明示的に型が設定されていない場合に、Nuがその出力を表すために使用する。文字列またはバイナリのみの出力型を宣言しているコマンドは、Unknownを使用するのではなく、出力バイト・ストリームを明示的に適切にタイプし、正しい型に強制する必要があります。

例
```json
{
  "ByteStream": {
    "id": 7,
    "span": {
      "start": 49011,
      "end": 49027
    },
    "type": "String"
  }
}
```
### [`LabeledError`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#labelederror)

[詳細](https://docs.rs/nu-protocol/latest/nu_protocol/struct.LabeledError.html).ラベルの付いたスパンをいくつでも指定できる、柔軟で汎用的なエラータイプ。

| Field      | Type                  | Usage                                                                                                          |
| ---------- | --------------------- | -------------------------------------------------------------------------------------------------------------- |
| **msg**    | string                | The main error message to show at the top of the error.                                                        |
| **labels** | `ErrorLabel` array?   | Spans and messages to label the error in the source code.                                                      |
| **code**   | string?               | A unique machine- and search-friendly code that can be matched against, e.g. `nu::shell::missing_config_value` |
| **url**    | string?               | A URL that links to additional information about the error.                                                    |
| **help**   | string?               | Additional help for the error, usually a hint about what the user might try.                                   |
| **inner**  | `LabeledError` array? | Additional errors referenced by the error, possibly the cause(s) of this error.                                |
ほとんどのフィールドは必須ではありません。ErrorLabel（labels配列）は以下のとおり：

|Field|Type|Usage|
|---|---|---|
|**text**|string|The message for the label.|
|**span**|[`Span`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#span)|The span in the source code that the label should point to.|
Tip:
> ν-pluginクレートのRustソースコードを読むと、ここでLabeledErrorが指定されている多くの場所が、実際にはその実装ではShellErrorとして表現されています。しかし、ShellErrorは常にLabeledErrorであるかのようにシリアライズされるので、この2つの違いはプロトコル内では無視できます。

例
```json
{
  "msg": "A really bad error occurred",
  "labels": [
    {
      "text": "I don't know, but it's over nine thousand!",
      "span": {
        "start": 9001,
        "end": 9007
      }
    }
  ],
  "code": "my_plugin::bad::really_bad",
  "url": "https://example.org/my_plugin/error/bad/really_bad.html",
  "help": "you can solve this by not doing the bad thing",
  "inner": [
    {
      "msg": "The bad thing"
    }
  ]
}
```
### [`Config`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#config)
[詳細](https://docs.rs/nu-protocol/latest/nu_protocol/struct.Config.html).例えば、Rust Ordering型をリテラル文字列としてシリアライズする：
```js
'Less'; // left hand side is less than right hand side
'Equal'; // both values are equal
'Greater'; // left hand side is greater than right hand side
```

### [`Operator`](https://www.nushell.sh/contributor-book/plugin_protocol_reference.html#operator)
[詳細](https://docs.rs/nu-protocol/latest/nu_protocol/ast/enum.Operator.html).serde のデフォルトの enum 表現でシリアライズされます。例
```js
{ "Math": "Append" }           // ++   Math(Append)
{ "Bits": "BitOr" }            // |    Bits(BitOr)
{ "Comparison": "RegexMatch" } // =~   Comparison(RegexMatch)
```