zsite generatorの一つ

## HP
[The world’s fastest framework for building websites | Hugo](https://gohugo.io/)

## Quick Start
[Quick start | Hugo](https://gohugo.io/getting-started/quick-start/)
```
hugo new site quickstart
cd quickstart
git init
git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke
echo "theme = 'ananke'" >> hugo.toml
hugo server
```
themeの削除
```
sed '/theme =/d' hugo.toml
git rm ${サブモジュールパス}
git commit ...
```
## Hosting
- [Hosting and deployment | Hugo](https://gohugo.io/hosting-and-deployment/)
	- [Host on GitHub Pages | Hugo](https://gohugo.io/hosting-and-deployment/hosting-on-github/)
- [GitHub Actions による GitHub Pages への自動デプロイ #GitHub - Qiita](https://qiita.com/peaceiris/items/d401f2e5724fdcb0759d)

## Themes
- [Complete List | Hugo Themes](https://themes.gohugo.io/)
	- [GitHub - McShelby/hugo-theme-relearn: A theme for Hugo designed for documentation](https://github.com/McShelby/hugo-theme-relearn)
	- よさげ
		- [Relearn | Hugo Themes](https://themes.gohugo.io/themes/hugo-theme-relearn/)
			- [Hugo Relearn Theme](https://mcshelby.github.io/hugo-theme-relearn/)
		- [Dark Theme Editor | Hugo Themes](https://themes.gohugo.io/themes/dark-theme-editor/)
		- [E25DX | Hugo Themes](https://themes.gohugo.io/themes/e25dx/)
		- [Amethyst | Hugo Themes](https://themes.gohugo.io/themes/amethyst/)
		  Obsidian-compatible Hugo theme for personal notes
		  - [Whisper | Hugo Themes](https://themes.gohugo.io/themes/hugo-whisper-theme/)
		    samplle is OK. .Site.IsServer -> hugo.IsServer
## Module
- Hugo module
  Hugoモジュールは、Hugoの中核となる構成要素です。 モジュールは、あなたのメインプロジェクトにも、Hugoで定義されている7つのコンポーネントタイプ(静的、コンテンツ、レイアウト、データ、アセット、国際化、アーキタイプ)の1つ以上を提供する小さなモジュールにもなります。 モジュールを好きなように組み合わせることができ、Hugo以外のプロジェクトのディレクトリをマウントして、仮想的な大きなユニオンファイルシステムを形成することもできます。
	- [martignoni/hugo-notice: A Hugo theme component to display nice notices](https://github.com/martignoni/hugo-notice)
## Shortcodes
Hugoのshortcodesは，テンプレートファイルとして用意したhtmlを呼び出すもの
- Collectiohns
	- [hugo-shortcodes · GitHub Topics](https://github.com/topics/hugo-shortcodes)
		- [RoneoOrg/hugo-shortcode-roneo-collection: A shortcode collection for Hugo](https://github.com/RoneoOrg/hugo-shortcode-roneo-collection?tab=readme-ov-file)
		- [mfg92/hugo-shortcode-gallery: A theme component with a gallery shortcode for the static site generator hugo.](https://github.com/mfg92/hugo-shortcode-gallery?tab=readme-ov-file)
	- [hugo-theme-component · GitHub Topics](https://github.com/topics/hugo-theme-component)


## Resource
- [Hugo再入門](https://zenn.dev/shotakaha/scraps/1075f3199aa570)
- [Hugo で静的なサイト・ブログを構築しよう #AdventCalendar - Qiita](https://qiita.com/peaceiris/items/ef38cc2a4b5565d0dd7c)
- [静的サイトジェネレータ「Hugo」と技術文書公開向けテーマ「Docsy」でOSSサイトを作る | さくらのナレッジ](https://knowledge.sakura.ad.jp/22908/)
- [Hugoを使うページ](https://garretlab.web.fc2.com/hugo/)
  contentsフォルダの構成がよくわかる

## Tutorial
- [Hugo 入門 · Go & Hugo ドキュメント v5.3](https://juggernautjp.info/getting-started/)
#### Make site
1. Set site information
```hugo.toml
baseURL = 'https://example.org/'
languageCode = 'en-us'
title = 'My New Hugo Site'
theme = 'hugo-theme-relearn'
```
2. Create a page
```
# Top page
hugo new _index.md
# single page
hugo new <article-title>.md
# single page with hieracy
hugo new <directory>/<article-title>.md
```
#### Directory
```
hugo-blog
 ├──archetypes   -> コンテンツの雛形格納場所 （hugo newコマンドで生成）
 ├──assets       -> アセットファイル格納場所 （テーマをそのまま使うため、未使用）
 ├──content      -> コンテンツ格納場所 （Markdownファイル）
 ├──layouts      -> レイアウト格納場所 （HTMLファイル / テーマをそのまま使うため、未使用)
 ├──static       -> 静的ファイル格納場所 （画像ファイルなど）
 ├──data         -> データ格納場所 （JSON,YAML,TOML形式 / （未使用)
 ├──themes       -> サイトのテーマ格納場所 （ananke を使用）
 └──hugo.toml    -> サイトの設定ファイル （v0.110.0 にて config.toml から名称変更）
```
#### [Shortcodes | Hugo](https://gohugo.io/content-management/shortcodes/)
```hugo
{{<notice type="note">}} hoge {{</notice>}}
```

#### Archetypes
アーキタイプとは、新しいコンテンツのテンプレートである。
コンテンツファイルは、フロントマターとマークアップから構成されます。 マークアップは通常Markdownですが、Hugoは他のコンテンツフォーマットもサポートしています。 フロントマターはTOML、YAML、またはJSONです。 hugo new contentコマンドは、テンプレートとしてアーキタイプを使用して、コンテンツディレクトリに新しいファイルを作成します。 これはデフォルトのアーキタイプです
- [Hugoで新規記事を作成するときのTips的なメモ #Go - Qiita](https://qiita.com/n0bisuke/items/4701481c3bca4df81b0b)
#### Layout
- [Hugo のレイアウトの仕組み - Marbles Day](https://marbles.hatenablog.com/entry/2020/11/22/204751)
##### Partial
サイトを構築する際に、共通部分を部品化する仕組みがたいてい[CMS](http://d.hatena.ne.jp/keyword/CMS)にはあるが、Hugo も partial という仕組みを備えている.とりあえず`layouts/index.html`に直書きしているヘッダーやフッターを部品化してみる.

`layouts/partials/`というフォルダを作って、配下に`header.html`と`footer.html`を置く.

### [McShelby/hugo-theme-relearn: A theme for Hugo designed for documentation](https://github.com/McShelby/hugo-theme-relearn)
- [Hugo Relearn Theme](https://mcshelby.github.io/hugo-theme-relearn/)
- [Amethyst | Hugo Themes](https://themes.gohugo.io/themes/amethyst/)
#### Install
```
hugo new site my-new-site
cd my-new-site
cat - <<-EOS >> hugo.toml
theme = 'hugo-theme-relearn'
EOS
git init
git submodule add --depth 1 https://github.com/McShelby/hugo-theme-relearn.git themes/hugo-theme-relearn

# Create home page
hugo new --kind home _index.md
# Create chpater page
hugo new --kind chapter basics/_index.md
# Create your First Content Pages
hugo new basics/first-content/_index.md
hugo new basics/second-content/index.md
hugo new basics/third-content.md

# Open http://localhost:1313
hugo serve --configDir themes/hugo-theme-relearn/config --layoutDir themes/hugo-theme-relearn/layouts
# build & deploy
hugo
```
#### Deploy
- [Hosting and deployment | Hugo](https://gohugo.io/hosting-and-deployment/)
## Obsidian

- [Publishing an Obsidian vault with Hugo - Jacob Kaplan-Moss](https://jacobian.org/til/hugo-obsidian/)
- [GitHub - devidw/obsidian-to-hugo: Process Obsidian notes to publish them with Hugo. Supports transformation of Obsidian wiki links into Hugo shortcodes for internal linking.](https://github.com/devidw/obsidian-to-hugo)
- [GitHub - dashedstripes/obsidian-to-hugo: An Obsidian Plugin to export notes to Hugo](https://github.com/dashedstripes/obsidian-to-hugo)
- [Obsidian の Tips ： 現在編集している Hugo コンテンツをプレビュー | yamnor.me](https://yamnor.me/2023-10-15-1225/)
- [Obsidian → Hugo の運用方法 – 公開ノート](https://qawatake.com/notes/211205-183554/)
- [Zenn & Hugo in Obsidian : OHZフローによるナレッジベースとアウトプットコンテンツの完全統括](https://zenn.dev/estra/articles/ohzflow-zenn-hugo-obsidian)

### Tools
- [devidw/obsidian-to-hugo: Process Obsidian notes to publish them with Hugo. Supports transformation of Obsidian wiki links into Hugo shortcodes for internal linking.](https://github.com/devidw/obsidian-to-hugo)

## Directory structure

```
.
├── archetypes
│   └── default.md
├── assets
├── content
├── data
├── hugo.toml
├── i18n
├── layouts
├── public
│   ├── 404.html
│   ├── ananke
│   │   └── css
│   │       ├── main.css.map
│   │       └── main.min.css
│   ├── categories
│   │   ├── index.html
│   │   └── index.xml
│   ├── images
│   │   └── gohugo-default-sample-hero-image.jpg
│   ├── index.html
│   ├── index.xml
│   ├── sitemap.xml
│   └── tags
│       ├── index.html
│       └── index.xml
├── resources
│   └── _gen
│       └── assets
│           └── ananke
│               └── css
│                   ├── main.css_9d7c906d8fe82fddbbd923faebb24419.content
│                   └── main.css_9d7c906d8fe82fddbbd923faebb24419.json
├── static
└── themes
    └── ananke
        ├── CHANGELOG.md
        ├── LICENSE.md
        ├── README.md
        ├── archetypes
        │   └── default.md
        ├── assets
        │   └── ananke
        │       ├── css
        │       │   ├── _code.css
        │       │   ├── _hugo-internal-templates.css
        │       │   ├── _social-icons.css
        │       │   ├── _styles.css
        │       │   └── _tachyons.css
        │       ├── dist
        │       │   └── main.css_5c99d70a7725bacd4c701e995b969fea.css
        │       └── socials
        │           ├── facebook.svg
        │           ├── github.svg
        │           ├── gitlab.svg
        │           ├── instagram.svg
        │           ├── keybase.svg
        │           ├── linkedin.svg
        │           ├── mastodon.svg
        │           ├── medium.svg
        │           ├── rss.svg
        │           ├── slack.svg
        │           ├── stackoverflow.svg
        │           ├── tiktok.svg
        │           ├── twitter.svg
        │           └── youtube.svg
        ├── config.yaml
        ├── exampleSite
        │   ├── config.toml
        │   ├── content
        │   │   ├── en
        │   │   │   ├── _index.md
        │   │   │   ├── about
        │   │   │   │   └── index.md
        │   │   │   ├── contact.md
        │   │   │   └── post
        │   │   │       ├── _index.md
        │   │   │       ├── chapter-1.md
        │   │   │       ├── chapter-2.md
        │   │   │       ├── chapter-3.md
        │   │   │       ├── chapter-4.md
        │   │   │       ├── chapter-5.md
        │   │   │       └── chapter-6.md
        │   │   └── fr
        │   │       ├── _index.md
        │   │       ├── contact.md
        │   │       └── post
        │   │           ├── _index.md
        │   │           └── chapter-1.md
        │   ├── go.mod
        │   ├── go.sum
        │   └── static
        │       └── images
        │           ├── Pope-Edouard-de-Beaumont-1844.jpg
        │           ├── Victor_Hugo-Hunchback.jpg
        │           ├── esmeralda.jpg
        │           └── notebook.jpg
        ├── go.mod
        ├── i18n
        │   ├── bg.toml
        │   ├── ca.toml
        │   ├── cs.toml
        │   ├── de.toml
        │   ├── en.toml
        │   ├── es.toml
        │   ├── fi.toml
        │   ├── fr.toml
        │   ├── he.toml
        │   ├── hi.toml
        │   ├── hu.toml
        │   ├── it.toml
        │   ├── ja.toml
        │   ├── nl.toml
        │   ├── no.toml
        │   ├── pl.toml
        │   ├── pt.toml
        │   ├── ru.toml
        │   ├── sv.toml
        │   ├── tr.toml
        │   ├── uk.toml
        │   ├── zh-tw.toml
        │   └── zh.toml
        ├── images
        │   ├── screenshot.png
        │   └── tn.png
        ├── layouts
        │   ├── 404.html
        │   ├── _default
        │   │   ├── baseof.html
        │   │   ├── by.html
        │   │   ├── list.html
        │   │   ├── single.html
        │   │   ├── summary-with-image.html
        │   │   ├── summary.html
        │   │   ├── taxonomy.html
        │   │   └── terms.html
        │   ├── index.html
        │   ├── page
        │   │   └── single.html
        │   ├── partials
        │   │   ├── commento.html
        │   │   ├── func
        │   │   │   ├── GetFeaturedImage.html
        │   │   │   ├── GetLanguageDirection.html
        │   │   │   ├── socials
        │   │   │   │   ├── Get.html
        │   │   │   │   ├── GetBuiltInServicesDefaults.html
        │   │   │   │   ├── GetRegisteredServices.html
        │   │   │   │   ├── GetServiceData.html
        │   │   │   │   └── GetServiceIcon.html
        │   │   │   ├── style
        │   │   │   │   ├── GetMainCSS.html
        │   │   │   │   └── GetResource.html
        │   │   │   └── warn.html
        │   │   ├── head-additions.html
        │   │   ├── i18nlist.html
        │   │   ├── menu-contextual.html
        │   │   ├── new-window-icon.html
        │   │   ├── page-header.html
        │   │   ├── site-favicon.html
        │   │   ├── site-footer.html
        │   │   ├── site-header.html
        │   │   ├── site-navigation.html
        │   │   ├── site-scripts.html
        │   │   ├── site-style.html
        │   │   ├── social-follow.html
        │   │   ├── social-share.html
        │   │   ├── summary-with-image.html
        │   │   ├── summary.html
        │   │   ├── svg
        │   │   │   ├── new-window.svg
        │   │   │   └── tiktok.svg
        │   │   └── tags.html
        │   ├── post
        │   │   ├── list.html
        │   │   └── summary.html
        │   ├── robots.txt
        │   └── shortcodes
        │       └── form-contact.html
        ├── package.hugo.json
        ├── package.json
        ├── resources
        │   └── _gen
        │       └── assets
        │           └── css
        │               └── ananke
        │                   └── css
        │                       ├── main.css_83735de7ca999e9c17f3419b41b93fdb.content
        │                       └── main.css_83735de7ca999e9c17f3419b41b93fdb.json
        ├── stackbit.yaml
        ├── static
        │   └── images
        │       └── gohugo-default-sample-hero-image.jpg
        └── theme.toml
```