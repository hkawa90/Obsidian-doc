## [GitHub - zellij-org/zellij: A terminal workspace with batteries included](https://github.com/zellij-org/zellij?tab=readme-ov-file)

![What is Zellij? Terminal workspace management - YouTube](https://www.youtube.com/watch?v=gtjPeTCkm-8&t=35s)
[Zellij](https://github.com/zellij-org/zellij?tab=readme-ov-file#origin-of-the-name)は、開発者、運用志向の人々、およびターミナルを愛するすべての人を対象としたワークスペースです。同様のプログラムは、「ターミナルマルチプレクサ」と呼ばれることもあります。

Zellijは、パワーのためにシンプルさを犠牲にしてはならないという哲学に基づいて設計されており、箱から出してすぐに使える優れたエクスペリエンスと、ユーザーの指先にある高度な機能に誇りを持っています。

Zellijは、初心者とパワーユーザーの両方を対象としており、深いカスタマイズ性、[レイアウト](https://zellij.dev/documentation/layouts.html)による個人的な自動化、真のマルチプレイヤーコラボレーション、フローティングペインやスタックペインなどの独自のUX機能、WebAssemblyにコンパイルできる任意の言語でプラグインを作成できる[プラグインシステム](https://zellij.dev/documentation/plugins.html)を可能にします。

まず、Zellij[をインストールし](https://zellij.dev/documentation/installation.html)、[Screencasts & Tutorials](https://zellij.dev/screencasts/)を確認してください。

今後の計画の詳細については、[ロードマップ](https://github.com/zellij-org/zellij?tab=readme-ov-file#roadmap)の今後の機能についてお読みください。

### Setup
```sh
`echo` `'eval "$(zellij setup --generate-auto-start bash)"'` `>> ~/.bashrc`
mkdir` `-p ~/.config/zellij/themes
mkdir` `-p ~/.config/zellij/layouts
mkdir` `-p ~/.config/zellij/plugins
```
### Configuration
何も設定しないで起動するとWizardが動く。
![[Pasted image 20241110160448.png]]
[Configuration - Zellij User Guide](https://zellij.dev/documentation/configuration.html#configuration)を参考に設定する

Session, Tab（screen), Pane(tab内のshellが動作する単位)で構成されている。pane操作はpane-modeで、tab操作はtab-modeで行う。lock-modeはこのモード移行ができない状態で、Ctrl-p, Ctrl-tでmode移行しない。

```dot
digraph finite_state_machine {
	normal -> pane [label = "Ctrl-p"];
	pane -> normal [label = "Ctrl-p"];
	normal -> lock [label = "Ctrl-g"];
	lock -> normal [label = "Ctrl-g"];
	normal -> tab [label = "Ctrl-t"];
	tab -> normal [label = "Ctrl-t"];	
}
```
まずはデフォルト設定を設定ファイルに書き出す。
```sh
mkdir ~/.config/zellij
zellij setup --dump-config > ~/.config/zellij/config.kdl
```
設定ファイルは[The KDL Document Language](https://kdl.dev/)で記述されている。
### Doc
- [Introduction - Zellij User Guide](https://zellij.dev/documentation/introduction)
###  Articles
- [Rust製ターミナルマルチプレクサのZellijに入門してみる](https://zenn.dev/gosarami/articles/4becaa18273216fec5ee)
- [Zellij ターミナルワークスペースと WebAssembly プラグイン | hiromasa.another :o)](https://another.maple4ever.net/archives/3271/)