## trace-nu_plugin
### Install

```shell
cargo add trace_nu_plugin
```
### Usage
```shell
> plugin add -s ~/vc/sjg/dev.rust/trace_nu_plugin/target/debug/trace_nu_plugin ~/vc/tesujimath/nu_plugin_bash_env/nu_plugin_bash_env
> plugin use bash_env
```

Note: [GitHub - tesujimath/nu\_plugin\_bash\_env: A Bash environment plugin for Nushell](https://github.com/tesujimath/nu_plugin_bash_env)

pluginへの入力は`in.raw`の拡張子,pluginの出力は`out.raw`に出力される．