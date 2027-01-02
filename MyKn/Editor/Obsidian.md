## Tips:
- `[[`と入力でリンク候補がでてくるので，それを選択．

- [📒Obsidian逆引きレシピ - Minerva](https://minerva.mamansoft.net/%F0%9F%93%97Obsidian%E9%80%86%E5%BC%95%E3%81%8D%E3%83%AC%E3%82%B7%E3%83%94/%F0%9F%93%92Obsidian%E9%80%86%E5%BC%95%E3%81%8D%E3%83%AC%E3%82%B7%E3%83%94)
- [Obsidian｜使いかたとコツ（目次） #Markdown - Qiita](https://qiita.com/hann-solo/items/ac8fa75394813e8adcf4)
- hash tag
	- 同一用語で検索できる, 数字だけのtagはinvalid
	- `/`でタグを階層化できる `#hoge/foo`
- Callouts `[!info]`でタイプを指定する. ほかに`note` , `tip` , `faq`, `question`, `example` などがある
> [!cite]
> hoge
> hoge hoge

## Functions
- Template
	- [Obsidianのテンプレート機能を使う - ネコの耳に念仏](https://hack-life.hatenablog.com/entry/obsidian-template)

## YAML frontmatter

- title : noteのタイトル
- date: 作成ないし修正日時
- tags: タグの配列. タグで検索したり
- publish: 公開するかしているするフラグ
- alias: 別名
- `cssclass`: 任意のcssクラスを追加することができます。
## Plugins

- [Plugins - Obsidian](https://obsidian.md/plugins)
	- [Obsidianのお気に入りリストと強化プラグイン - 虎（牛）龍未酉2.1](https://masatler.hatenablog.com/entry/2023/12/08/084000)
	- [Fevol/obsidian-translate: Translate text and entire notes in Obsidian](https://github.com/Fevol/obsidian-translate)
	- [qawatake/obsdconv: convert obsidian markdowns in multiple ways](https://github.com/qawatake/obsdconv)
	- [【Obsidian】2023 年でオススメのプラグイン 66 選](https://zenn.dev/hk_ilohas/articles/obsidian-plugins-2023)
	- [さらに便利に！Obsidianプラグインのインストール方法！ - でじぇろぐ](https://degelog.com/obsidian-plugin-how-to-install/)
	- [タグペイン - Obsidian 日本語ヘルプ - Obsidian Publish](https://publish.obsidian.md/help-ja/%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3/%E3%82%BF%E3%82%B0%E3%83%9A%E3%82%A4%E3%83%B3#:~:text=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%95%E3%83%A9%E3%83%83%E3%83%88)
	  利用しているすべてのタグをタグカウントと共に表示するパネルを右側に追加できます。
		  - [Obsidianでファイル毎にメタデータやCSSクラスを設定する](https://zenn.dev/slm/articles/498eec4092d58c)

## Resources

- [ここからはじめる - Obsidian 日本語ヘルプ - Obsidian Publish](https://publish.obsidian.md/help-ja/%E3%81%93%E3%81%93%E3%81%8B%E3%82%89%E3%81%AF%E3%81%98%E3%82%81%E3%82%8B)
## Export to HUGO

- [Obsidian -> Github -> Cloudflare Pages with Hugo - 窓屋](https://tdenc.com/posts/20231015-215102/)
- [notkmhn/obyde: A minimal tool to convert a "standardly" configured Obsidian vault to a Jekyll or Hugo blog.](https://github.com/notkmhn/obyde)
- [ukautz/obsidian-meets-hugo: Command line tool to export Obsidian Vault into Hugo published website](https://github.com/ukautz/obsidian-meets-hugo)

- YAMLフロントマター　ファイル先頭で`-`を3回入力すると下記プロパティ入力となる
![[Pasted image 20240917225124.png]]
### **[obsidian-to-hugo](https://github.com/devidw/obsidian-to-hugo)**
Obsidian のノートを Hugo で公開するために処理します。 内部リンクのために、Obsidian wikiのリンクをHugoのショートコードに変換します。
インストールのためのpip3がインストールできない場合があります。
- [Ubuntuでpip/pip3がインストールできないときの対処法 | Python - BioErrorLog Tech Blog](https://www.bioerrorlog.work/entry/install-pip-pip3-ubuntu)
- [[備忘録]pipを実行時の「error: externally-managed-environment」の解決方法](https://zenn.dev/tamanegi/articles/cab4ceba142b4d)
Obsidian wikiのリンクは、
```
Wikilink: `[[Three laws of motion]]`
```
Markdownのリンク
```markdown
[リンクテキスト](URL "タイトル")
```

## Cheat Sheet
- [Markdown Cheat Sheet](https://publish-01.obsidian.md/access/09cfa50ec31c0f01873549787f02a7e0/assets/Markdown%20Cheat%20Sheet.pdf)
- [ieshreya/Obsidian-Cheat-Sheet: all the basic cheatsheets you need to get started to make notes in obsidian.](https://github.com/ieshreya/Obsidian-Cheat-Sheet)
- [Custom Markdown cheatsheet for the note-taking app Obsidian](https://gist.github.com/JulianGR/f33bcd5c52785757851db4569c09f99d)
- [Definitive Obsidian Markdown Cheatsheet: Complete Syntax Reference - Face Dragons](https://facedragons.com/personal-development/obsidian-markdown-cheatsheet/)