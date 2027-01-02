
## Build

- [Emacs を正しくビルドするために configure.ac を理解する ||| Apribase](https://apribase.net/2023/08/20/emacs-configure-ac/)
- [[emacs build on WSL]]
- [Ubuntu 22.04 (WSL) に Emacs 29.2 をインストール | Wurly's blog](http://cha.la.coocan.jp/wp/2024/02/12/post-1121/)
- [Building Emacs from Source with pgtk - (think)](https://batsov.com/articles/2021/12/19/building-emacs-from-source-with-pgtk/)
## Install

- [emacs 30.05 on Ubuntu 22.04.03 LTS with WSL2 in Windows 11 Pro #Emacs - Qiita](https://qiita.com/clothoid/items/dcc8e83079da2fecc4e7)
- 
[GitHub - conao3/leaf.el: Flexible, declarative, and modern init.el package configuration](https://github.com/conao3/leaf.el?tab=readme-ov-file#install)

https://qiita.com/conao3/items/347d7e472afd0c58fbd7
https://github.com/uwabami/emacs
https://zenn.dev/zenwerk/scraps/b1280f66c8d11a
https://github.com/RyodoTanaka/.emacs.d/blob/master/init.el
https://scrapbox.io/pogi-log/use-package%E3%81%8B%E3%82%89leaf%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C

Manual
- [gnu.org/software/emacs/manual/pdf/elisp.pdf](https://www.gnu.org/software/emacs/manual/pdf/elisp.pdf)

Package
- [package: パッケージ管理ツール | Emacs JP](https://emacs-jp.github.io/packages/package)
Lisp
- Scratchバッファでlisp式評価
  式の最後のところでC-j　[Emacs設定講座 その3「scratch バッファと eval(評価)」。 - 日々、とんは語る。](https://tomoya.hatenadiary.org/entry/20090215/1234692209)
  
## Configure

### 日本語入力

- input method framework を使わない方法
	- mozc-with-jp-dict パッケージをダウンロード、展開します。
	  https://aur.archlinux.org/cgit/aur.git/snapshot/mozc-with-jp-dict.tar.gz
	  makepkg -s
	- [UbuntuでMozcの新しいバージョンをビルドするには](https://zenn.dev/phoepsilonix/articles/0c492a22a3c9d0)
		- [Releases · phoepsilonix/mozc](https://github.com/phoepsilonix/mozc/releases)

	- [emacs-mozc を動かすための設定（WSL 設定編） - NTEmacs @ ウィキ - atwiki（アットウィキ）](https://w.atwiki.jp/ntemacs/pages/61.html)
	- [WSL2 + Emacs pgtk + mozc.el で日本語入力する - インゲージ開発者ブログ](https://blog.ingage.jp/entry/2024/03/05/090000)
	- 
- [Ubuntu 22.04 (WSL) に Emacs 29.2 をインストール | Wurly's blog](http://cha.la.coocan.jp/wp/2024/02/12/post-1121/)
	-  (pgtk向け)WSL上のEmacsからWindowsへコピー＆ペーストを可能にする
	- アイコンテーマのインストールとテーマの設定

- [emacs-mozcを快適に使う #Emacs - Qiita](https://qiita.com/minoruGH/items/75933b06d2f46c21d9b1)
```sh
sudo apt-get install -y mozc-server emacs-mozc emacs-mozc-bin mozc-data mozc-utils-gui
```

```.Xresources
! ~/.Xresources
! Emacs XIMを無効化
Emacs*useXIM: false
```

[My Emacs Config - ぐるっとぐりっど](https://www.grugrut.net/posts/my-emacs-init-el/)
- [麦汁's Emacs Config :: 麦汁's Emacs Config](https://mugijiru.github.io/.emacs.d/)
- [minoru's Emacs Config](https://minorugh.github.io/emacs.d/)
[Emacsのフォントを設定する #Emacs - Qiita](https://qiita.com/j8takagi/items/01aecdd28f87cdd3cd2c)
[Emacsのウィンドウタイトルをコマンドで変更する方法](https://yutarine.blogspot.com/2017/09/emacs.html)
[emacs-mozcを快適に使う #Emacs - Qiita](https://qiita.com/minoruGH/items/75933b06d2f46c21d9b1)
[[正式リリース]leaf.elで雑然としたEmacs設定ファイル「init.el」をクリーンにする #Emacs - Qiita](https://qiita.com/conao3/items/dc88bdadb0523ef95878)

[minoru's Emacs Config](https://minorugh.github.io/emacs.d/)
[My Emacs Config - ぐるっとぐりっど](https://www.grugrut.net/posts/my-emacs-init-el/)
[GitHub - uwabami/emacs: Emacs の設定ファイル群](https://github.com/uwabami/emacs)
[Emacs備忘録（２０２４年版） #Vim - Qiita](https://qiita.com/nobuyuki86/items/122e85b470b361ded0b4#nerd-icons)

※ Emacs をコンソールで利用する場合は、mozc-candidate-style を 'echo-area に設定する方法もあります。

(setq mozc-candidate-style 'echo-area)

[Emacs の Symbol’s function definition is void: make-closure エラー | ゴルディアスの涙目](https://gordiustears.net/emacs-%E3%81%AE-symbols-function-definition-is-void-make-closure-%E3%82%A8%E3%83%A9%E3%83%BC/)
[

Symbol's function definition is void: make-closure
が出たので，

M-: (byte-recompile-directory package-user-dir nil 'force)

sudo apt -y install texinfo
```elisp
(setq mozc-candidate-style 'echo-area)
```
### el-get
```
cd .emacs.d
git cloen https://github.com/dimitri/el-get.git
```

MELPAかELPAに存在するパッケージは自動的に `:ensure t` が展開されます。`:ensure` はpacakge.elを使用してパッケージをインストールする設定です。

### Registers
Emacsの_レジスター(registers)は、テキストや矩形領域、位置、その他、後で使うものを保存するための小部屋です。一度テキストや矩形領域をレジスターに保存すれば、それをバッファーに何度もコピーできます。一度場所をレジスターに保存すれば、何度でもその場所にジャンプして戻ることができます。
[GNU Emacs Manual(Japanese Translation): Registers](https://ayatakesi.github.io/emacs/24.5/Registers.html)
```
;; view register
M-x view-register RET r
```
##### point-to-register/ jump-to-register
レジスターに位置を保存する
##### copy-to-register / insert-register / M-x append-to-register RET r / M-x prepend-to-register RET r
同じテキストのコピーを何回も挿入したいとき、killリングからyankするのは不便です。なぜなら何かkillするたびに、そのエントリーはリングの下の方へ移動してしまうからです。代替として、テキストをレジスターに保存して、後で取り出す方法があります。
##### copy-rectangle-to-register / insert-register
レジスターには線形のテキストだけでなく、矩形領域も保存できます。
##### window-configuration-to-register / frameset-to-register
選択されたフレームのウィンドウの設定や、すべてのフレームのすべてのウィンドウの設定もレジスターに保存して、後で設定を復元することができます。C-x r j rを使うと、ウィンドウまたはフレームの設定を復元できます。
##### number-to-register / increment-register
数字をレジスターに保存して、その数字(10進)をバッファーに挿入したり、増加させるコマンドがあります。
```
;; レジスターrの数字をバッファーに挿入します
C-x r i r
```
### Bookmarks 
ブックマーク(Bookmarks)とは、ジャンプしたい位置を記録するレジスターのようなものです。レジスターとの違いは、長い名前をもつことができ、次のEmacsセッションに自動的に引き継がれることです。ブックマークの典型的な使い方は、さまざまなファイルの“どこを読んでいたか”を記録することです。
```
;; visitしているファイルのポイント位置に、ブックマークをセットします。
C-x r m RET
;; ポイント位置に、bookmarkという名前のブックマークをセットします(`bookmark-set`)。
C-x r m bookmark RET
;; bookmarkという名前のブックマークにジャンプします(`bookmark-jump`)。
C-x r b bookmark RET
;; すべてのブックマークを一覧します(`list-bookmarks`)。
C-x r l
現在のすべてのブックマークの値を、デフォルトのブックマークファイルに保存します。
M-x bookmark-save
```
### origami

```lisp
(define-key origami-mode-map (kbd "C-c C-f") 'origami-toggle-node)
```

```emacs lisp
|   |
|---|
|`;; Origami mode keys`|
|||||`(define-key global-map (kbd "C-x C-z") 'origami-mode-map)`|
|||||`(define-prefix-command 'origami-mode-map)`|
|||||`(define-key origami-mode-map (kbd "o") 'origami-open-node)`|
|||||`(define-key origami-mode-map (kbd "O") 'origami-open-node-recursively)`|
|||||`(define-key origami-mode-map (kbd "c") 'origami-close-node)`|
|||||`(define-key origami-mode-map (kbd "C") 'origami-close-node-recursively)`|
|||||`(define-key origami-mode-map (kbd "a") 'origami-toggle-node)`|
|||||`(define-key origami-mode-map (kbd "A") 'origami-recursively-toggle-node)`|
|||||`(define-key origami-mode-map (kbd "R") 'origami-open-all-nodes)`|
|||||`(define-key origami-mode-map (kbd "M") 'origami-close-all-nodes)`|
|||||`(define-key origami-mode-map (kbd "v") 'origami-show-only-node)`|
|||||`(define-key origami-mode-map (kbd "k") 'origami-previous-fold)`|
|||||`(define-key origami-mode-map (kbd "j") 'origami-forward-fold)`|
|||||`(define-key origami-mode-map (kbd "x") 'origami-reset)`|
```

### eshell
[#8 カスタマブルな Emacs Lisp 製シェル「eshell」 (Software Design 2014年12月号掲載記事) Emacs インストール 設定 使い方](http://emacs.rubikitch.com/sd1412-eshell/)
eshellはEmacs Lispで書かれたシェルです。Emacsとシェルといえば通常のシェル(bash、zshなど)をEmacsのバッファで動かすM-x shellがありますが、eshellはそれよりもEmacsとの親和性が強いです。

```
M-x eshell
```

## Scratch
評価方法は`C-j`
[Combobulate: Structured Movement and Editing with Tree-Sitter - Mastering Emacs](https://www.masteringemacs.org/article/combobulate-structured-movement-editing-treesitter)

### Tree-sitter
- [2024](https://zenn.dev/podhmo/scraps/9ea21658b74a5d)
- [How to Get Started with Tree-Sitter - Mastering Emacs](https://www.masteringemacs.org/article/how-to-get-started-tree-sitter)

### tab-bar-mode
- [[Home] Tab Bar Mode](https://www.emacswiki.org/emacs/TabBarMode)
- [tab-bar-modeを探検する | ROCKTAKEY's Site](https://blog.rocktakey.com/information-science/2020-d99103ba-db6f-5424-3053-087c12ab74be/)
coreなのだ．ウィンドウの配置を記憶する『タブ』を提供するシンプルな機能です。
### tab-line-mode
#### centaur-tabs
バッファをグルーピングしたタブバーを提供します。
#### neotree
サイドバーです。

#### minimap
#### projectile

#### rust-mode

#### org

[The Emacs Window Management Almanac | Karthinks](https://karthinks.com/software/emacs-window-management-almanac/)

## Latest
```shell
git clone https://github.com/mugijiru/.emacs.d.git
```

## Tips
###### `system-configuration-options`のdescribe-variableでbuildのoptionが表示される
```
emacs -nw -q --batch --eval '(message system-configuration-options)'
Loading /etc/emacs/site-start.d/00debian.el (source)...
--build x86_64-linux-gnu --prefix=/usr --sharedstatedir=/var/lib --libexecdir=/usr/libexec --localstatedir=/var/lib --infodir=/usr/share/info --mandir=/usr/share/man --with-libsystemd --with-pop=yes --enable-locallisppath=/etc/emacs:/usr/local/share/emacs/29.3/site-lisp:/usr/local/share/emacs/site-lisp:/usr/share/emacs/29.3/site-lisp:/usr/share/emacs/site-lisp --with-sound=alsa --without-gconf --with-mailutils --with-native-compilation --build x86_64-linux-gnu --prefix=/usr --sharedstatedir=/var/lib --libexecdir=/usr/libexec --localstatedir=/var/lib --infodir=/usr/share/info --mandir=/usr/share/man --with-libsystemd --with-pop=yes --enable-locallisppath=/etc/emacs:/usr/local/share/emacs/29.3/site-lisp:/usr/local/share/emacs/site-lisp:/usr/share/emacs/29.3/site-lisp:/usr/share/emacs/site-lisp --with-sound=alsa --without-gconf --with-mailutils --with-native-compilation --with-cairo --with-x=yes --with-x-toolkit=gtk3 --with-toolkit-scroll-bars ’CFLAGS=-g -O2 -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer -ffile-prefix-map=/build/emacs-0yuuFP/emacs-29.3+1=. -fstack-protector-strong -fstack-clash-protection -Wformat -Werror=format-security -fcf-protection -fdebug-prefix-map=/build/emacs-0yuuFP/emacs-29.3+1=/usr/src/emacs
```
###### Native compilation機能が有効化されていることを確認する
```sh
emacs -nw -q --batch --eval '(message system-configuration-features)' | grep NATIVE_COMP
```
> [!info]
> [emacsのNative compilation機能(elispのネイティブコンパイル)を試してみる  - Qiita](https://qiita.com/furandon_pig/items/78facc323df6761fd663)
###### all-the-icons
```
;;; font
(all-the-icons-install-fonts)
```

### Org
emacsに標準装備されているorg-modeは、emacsでアウトラインモードを実現するツールですが、それだけでなく、予定やプロジェクトの管理、TeXやhtmlへのエクスポートなど、テキストを扱う人にとって便利な非常に多くの機能が備わっています。

- [Org mode for GNU Emacs](https://orgmode.org/index.html)
	- [The Org Manual](https://orgmode.org/org.html)
	- [Org Mode Compact Guide](https://orgmode.org/orgguide.html)
	- [Hello Worg, the Org-Mode Community!](https://orgmode.org/worg/)
	- [Features | Org mode](https://orgmode.org/features.html)
### Features
#### Markup
次の記法でマークアップ(文書構造や視覚表現などの情報をコンピューターが正しく認識できるように、各構成要素に「タグ」と呼ばれる目印をつけて意味付けを行うこと)できる
[Markup for Rich Contents (The Org Manual)](https://orgmode.org/manual/Markup-for-Rich-Contents.html)
![[Pasted image 20240922230521.png]]
- Paragraph
  1行以上の空行で区切られた内容がパラグラフとして扱われる。
- 強調と等幅
   ‘*bold*’, ‘/italic/’, ‘_underlined_’, ‘=verbatim=’ and ‘~code~’,  ‘+strike-through+’ 
	- `C-c C-x C-f (`org-emphasize`)`
	  マーカー文字を促し、強調を挿入または変更する。 アクティブなリージョンがあれば、そのリージョンを新しい強調に変更する。 リージョンがない場合は、マーカー文字を挿入し、その間にカーソルを置く。
	バッファ内の強調マークアップ文字を隠すには、org-hide-emphasis-markers を t に設定します。
- Subscripts and Superscripts
  '^'と'\_'は上付き文字と下付き文字を示すのに使われる。 ASCIIテキストの可読性を高めるために、複数文字の下付き文字や上付き文字を中括弧で囲む必要はないが、それは構わない。 
	- `C-c C-x \ (`org-toggle-pretty-entities`)`
	  このコマンドはWYSIWYM方式で下付き文字と上付き文字を書式設定する。
- Special Symbols
  LaTeXのような構文を使って、ギリシャ文字を示す'˶'や矢印を示す'˶'のような特別な記号を挿入することができます。 これらの記号は補完が可能で、'˶'と数文字を入力してM-TABキーを押すだけで、可能な補完が表示されます。 このような記号が単語の中に必要な場合は、中括弧で終端する。
```org
Pro tip: Given a circle \Gamma of diameter d, the length of its circumference is \pi{}d.
```
	- `C-c C-x \ (`org-toggle-pretty-entities`)`
	  エンティティのUTF-8文字としての表示を切り替える。 これは、プレーンなASCIIのままであるバッファの内容を変更しないが、表示のためだけにUTF-8文字をオーバーレイする。
- Embedded LaTeX
  通常、ほとんどすべてのメモを取るには、プレーンASCIIで十分です。 例外として、科学的なメモがあり、しばしば数学的な記号や時折数式を必要とする。 LaTeXは科学文書の組版に広く使われている。 Orgモードは、LaTeXコードをファイルに埋め込むことをサポートしている。これは、多くの学者がLaTeXソースコードを書いたり読んだりすることに慣れており、また、多くのエクスポートバックエンド用にきれいな出力を生成するために容易に処理できるからである。
	- [LaTeX fragments](https://orgmode.org/manual/LaTeX-fragments.html)
	- [Previewing LaTeX fragments](https://orgmode.org/manual/Previewing-LaTeX-fragments.html)
	- [Using CDLaTeX to enter math](https://orgmode.org/manual/CDLaTeX-mode.html)
- [Literal Examples (The Org Manual)](https://orgmode.org/manual/Literal-Examples.html)
  マークアップされるべきでないリテラルな例を含めることができます。 このような例は等幅でタイプセットされるので、ソースコードや同様の例に適しています。
```org
#+BEGIN_EXAMPLE
  Some example from a text file.
#+END_EXAMPLE
```
	ただし、ひとつだけ制限がある。 '*'、',*'、'#+'、',#+'のいずれかで始まる行の直前にはカンマを挿入しなければならない。 Orgは、ブロックの内容にアクセスするときはいつでも、これらの追加カンマを透過的に取り除きます。
- [Images (The Org Manual)](https://orgmode.org/manual/Images.html)
  画像は、例えば、説明部分を持たない画像ファイル121へのリンクである。
	- `C-c C-x C-v (`org-toggle-inline-images`)`
	  リンク画像のインライン表示を切り替える。 プレフィックス引数で呼ばれた場合、リンクの説明がある画像も表示します。 変数 org-startup-with-inline-imagesを設定することで、起動時にインライン画像を表示させることができます。
- Captions
  文書の特定の部分にキャプションを割り当てるには、その直前に「CAPTION」キーワードを挿入します
```
#+CAPTION: This is the caption for the next table (or link)
| ... | ... |
|-----+-----|
```
- Horizontal Rules
  ダッシュだけで構成された線は、少なくとも5本は水平線として書き出される。
- [Creating Footnotes (The Org Manual)](https://orgmode.org/manual/Creating-Footnotes.html)
  脚注は0列目の角括弧内の脚注マーカーで始まり、インデントは許されない。 脚注は次の脚注定義、見出し、または連続する2行の空行で終わる。 脚注参照は、単にテキスト内の角括弧内のマーカーである。 マーカーは常に'fn:'で始まる。 例えば
```
The Org website[fn:1] now looks a lot better than it used to.
...
[fn:50] The link is: https://orgmode.org
```
Orgモードでは、番号ベースの構文が、名前付き脚注とオプションのインライン定義に拡張されます。 以下に有効な参照を示す：
	- ‘[fn:NAME]’
	  名前付き脚注参照で、NAMEは一意のラベル語、または自動作成を簡単にするために番号。
	- ‘[fn:: This is the inline definition of this footnote]’
	  無記名の脚注で、定義が参照箇所で直接与えられている。
	- ‘[fn:NAME: a definition]’
	  脚注のインライン定義で、脚注の名前も指定する。 Orgは同じノートに対して複数の参照を許可しているので、'[fn:NAME]'を使ってさらに参照を作ることができる。

#### Structured Editing
Orgドキュメントの基本的な構造はツリーであり、ネストされた折りたたみ可能なセクションがそのバックボーンを形成している。 ツリー全体を折りたたんだり展開したりするには、1回のキー操作 - タブ
#### Transparent Tables
強力なテーブルエディターを備えています。
- [The Spreadsheet (The Org Manual)](https://orgmode.org/manual/The-Spreadsheet.html)
- The [built-in table editor](https://orgmode.org/manual/Built_002din-Table-Editor.html) (manual)
- Org as a [spreadsheet](https://orgmode.org/manual/The-Spreadsheet.html) system (manual)
- Introduction to [editing tables](https://orgmode.org/worg/org-tutorials/tables.html) (Worg)
- Using [Org as a spreadsheet](https://orgmode.org/worg/org-tutorials/org-spreadsheet-intro.html) (Worg)
#### Superior Source Code
Orgは、JupyterやR Markdownのような計算ノートブックをはるかに超える機能を提供する。
- [Working with source code](https://orgmode.org/manual/Working-with-Source-Code.html) (manual)
- List of [supported languages](https://orgmode.org/worg/org-contrib/babel/languages/index.html) (Worg)
#### Export and Publish
Orgはオーサリングおよびパブリッシング・ツールであり、静的サイト・ジェネレーターからセルフ・パブリッシングのためのツール群まで、あらゆるものとして機能する。
- One poorly kept secret is that the Org website is written in Org!
- More on [markup](https://orgmode.org/manual/Markup-for-Rich-Contents.html) (manual)
- More on [exporting](https://orgmode.org/manual/Exporting.html) (manual)
- More on [publishing](https://orgmode.org/manual/Publishing.html) (manual)
- [Tutorial on publishing](https://orgmode.org/worg/org-tutorials/org-publish-html-tutorial.html) to HTML (Worg)
- [Tutorial on publishing](https://orgmode.org/worg/org-tutorials/org-latex-export.html  to LATEX (Worg)
#### Capture
Emacsのバッファや、ウェブブラウザ、PDFビューアなどの他のアプリケーションから、どこからでもキャプチャすることができます。 キャプチャテンプレートは、TODO項目の追加からマニュアルの該当箇所の引用、領収書の保存まで、さまざまなワークフローのために構造化されたデータを取り込む迅速で効果的な方法を提供します。
- More on [capturing](https://orgmode.org/manual/Capture.html) (manual)
##### Functions
- `M-x org-capture (`org-capture`)`
  キャプチャテンプレートメニューを表示します。 テンプレートが定義されている場合（キャプチャテンプレートを参照）、これらのテンプレートを選択するか、新しいOrgアウトラインノードをデフォルトテンプレートとして使用します。 テンプレートをターゲットファイルに挿入し、この新しいノードに絞られた間接バッファに切り替えます。 その後、必要な情報を挿入することができる。
- C-c C-c (`org-capture-finalize`)
  キャプチャバッファへの情報入力が終わると、C-c C-cはキャプチャ処理前のウィンドウ構成に戻るので、それ以上気を取られることなく作業を再開することができる。 プレフィックス引数で呼ばれた場合は、確定してからキャプチャした項目にジャンプする。
- `C-c C-w (`org-capture-refile`)`
  ノートを別の場所に整頓して、キャプチャプロセスを終了します（整頓とコピーを参照）。 これは通常のリファイリングコマンドが実行されるため、このコマンドを実行する瞬間のポイント位置が重要であることを理解してください。 親子ツリーを挿入した場合は、まずポイントを親に戻してください。 このコマンドに与えられたプレフィックス引数は、org-refileコマンドに渡されます。
- `C-c C-k (`org-capture-kill`)`
  キャプチャープロセスを中止し、前の状態に戻る。

[Emacs org-modeを使ってみる: (6) アジェンダ表示 - 屯遁のパズルとプログラミングの日記](https://tamura70.hatenadiary.org/entry/20100208/org)
[Emacs org-modeで快適タスク管理　入門 - 理科系の勉強日記](https://kenbell.hatenablog.com/entry/20121116/1353072530)
[Emacs の org-mode でスケジュール管理をしよう！ #Emacs - Qiita](https://qiita.com/zonkyy/items/821ea2b1e20f575c222f)
[Emacs org-agenda他を運用して１年経ったのでまとめる - メモ.org](https://maskaw.hatenablog.com/entry/2018/09/21/205910)
[org-mode :: 麦汁's Emacs Config](https://mugijiru.github.io/.emacs.d/org-mode/)
[Agenda 関係の設定 :: 麦汁's Emacs Config](https://mugijiru.github.io/.emacs.d/org-mode/agenda/)
[Emacs org-mode を使った仕事の進め方例(2021年) - メモ.org](https://maskaw.hatenablog.com/entry/2021/05/07/124204)
ここらへん勉強中
#### Agenda
アジェンダ・ビュー（TODO項目から生成されるレポート）により、日次、週次、月次ベースでタスクを確認することができます。 何百もの.orgファイルと何千ものタスクがあっても、アジェンダを使用すれば、やるべきことに集中し、ハイレベルな概要から直接目の前のタスクにジャンプして、素早く行動を起こすことができます。
- More on [agenda views](https://orgmode.org/manual/Agenda-Views.html) (manual)
- Tutorial on [agenda commands](https://orgmode.org/worg/org-tutorials/org-custom-agenda-commands.html) (Worg)

#### TODO items
Orgモードでは、TODOリストは個別のドキュメントとして保持されません。代わりに、TODO アイテムは ノートファイルの不可欠な部分 (TODO アイテムは通常出てくるため) メモを取りながら!Orgモードでは、ツリー内の任意のエントリを TODOアイテムであること。このように、情報が重複せず、 TODO アイテムが出現したコンテキスト全体は常に存在します。
もちろん、このTODOアイテム管理の手法は、それらを散らばらせます ノートファイル全体。Orgモードはこれを次のように補正します あなたがすべての事柄の概要を示す方法を提供します しなければならない。
- [Basic TODO Functionality](https://orgmode.org/manual/TODO-Basics.html)
	- `C-c a t` すべてのTODO一覧を表示
	- `C-c C-t (`org-todo`)` org-modeで状態を変更できる(TODO, DONE, CANCELなど)
	- `Shift-右矢印 Shift-左矢印` org-modeで状態を変更
	- `Shift-上矢印 Shift-下矢印`  org-modeで優先度を変更
	- タスク名の後ろに `[%]` や `[/]` を記述すると、1 段下の TODO リスト (サブタスク) の進捗を表示
	- 締め切りを入力する場合は `C-c C-d` を、作業予定日を入力する場合は `C-c C-s`　これらのキーを入力すると、カレンダーが表示されます。 `Shift-<方向キー>` でカーソルを移動できるので、入力したい日付までカーソル移動して `Enter` を
- [Extended Use of TODO Keywords](https://orgmode.org/manual/TODO-Extensions.html)
- [Progress Logging](https://orgmode.org/manual/Progress-Logging.html)
- [Priorities](https://orgmode.org/manual/Priorities.html)
- [Breaking Down Tasks into Subtasks](https://orgmode.org/manual/Breaking-Down-Tasks.html)
- [Checkboxes](https://orgmode.org/manual/Checkboxes.html)
#### [Exporting (The Org Manual)](https://orgmode.org/manual/Exporting.html)
- [The Export Dispatcher](https://orgmode.org/manual/The-Export-Dispatcher.html)
- [Export Settings](https://orgmode.org/manual/Export-Settings.html)
- [Table of Contents](https://orgmode.org/manual/Table-of-Contents.html)
- [Include Files](https://orgmode.org/manual/Include-Files.html)
- [Macro Replacement](https://orgmode.org/manual/Macro-Replacement.html)
- [Comment Lines](https://orgmode.org/manual/Comment-Lines.html)
- [ASCII/Latin-1/UTF-8 export](https://orgmode.org/manual/ASCII_002fLatin_002d1_002fUTF_002d8-export.html)
- [Beamer Export](https://orgmode.org/manual/Beamer-Export.html)
- [HTML Export](https://orgmode.org/manual/HTML-Export.html)
- [LaTeX Export](https://orgmode.org/manual/LaTeX-Export.html)
- [Markdown Export](https://orgmode.org/manual/Markdown-Export.html)
- [OpenDocument Text Export](https://orgmode.org/manual/OpenDocument-Text-Export.html)
- [Org Export](https://orgmode.org/manual/Org-Export.html)
- [Texinfo Export](https://orgmode.org/manual/Texinfo-Export.html)
- [iCalendar Export](https://orgmode.org/manual/iCalendar-Export.html)
- [Other Built-in Backends](https://orgmode.org/manual/Other-Built_002din-Backends.html)
- [Advanced Export Configuration](https://orgmode.org/manual/Advanced-Export-Configuration.html)
- [Export Region](https://orgmode.org/manual/Export-Region.html)
#### [The New Org-mode Exporter Framework](https://orgmode.org/worg/exporters/ox-overview.html)
```lisp
(eval-after-load "org"
	'(require 'ox-md nil t))
```

### Key bindings

```
Speed commands
==============

Outline Navigation
------------------
n   (org-speed-move-safe 'org-next-visible-heading)
p   (org-speed-move-safe 'org-previous-visible-heading)
f   (org-speed-move-safe 'org-forward-heading-same-level)
b   (org-speed-move-safe 'org-backward-heading-same-level)
F   org-next-block
B   org-previous-block
u   (org-speed-move-safe 'outline-up-heading)
j   org-goto
g   (org-refile '(4))

Outline Visibility
------------------
c   org-cycle
C   org-shifttab
    org-display-outline-path
s   org-toggle-narrow-to-subtree
k   org-cut-subtree
=   org-columns

Outline Structure Editing
-------------------------
U   org-metaup
D   org-metadown
r   org-metaright
l   org-metaleft
R   org-shiftmetaright
L   org-shiftmetaleft
i   (progn (forward-char 1) (call-interactively 'org-insert-heading-respect-content))
^   org-sort
w   org-refile
a   org-archive-subtree-default-with-confirmation
@   org-mark-subtree
#   org-toggle-comment

Clock Commands
--------------
I   org-clock-in # 作業時間計測開始
O   org-clock-out

Meta Data Editing
-----------------
t   org-todo
,   (org-priority)
0   (org-priority 32)
1   (org-priority 65)
2   (org-priority 66)
3   (org-priority 67)
:   org-set-tags-command
e   org-set-effort
E   org-inc-effort
W   (lambda (m) (interactive "sMinutes before warning: ") (org-entry-put (point) "APPT_WARNTIME" m))

Agenda Views etc
----------------
v   org-agenda
/   org-sparse-tree

Misc
----
o   org-open-at-point
?   org-speed-command-help
<   (org-agenda-set-restriction-lock 'subtree)
>   (org-agenda-remove-restriction-lock)

```
### Org mode Configuration

1. Orgファイルの置き場所
```lisp
(setq org-agenda-files '("~/Documents/org"))
```
テンプレートは、キャプチャアイテムのタイプや、ターゲットの場所によって使い分けることができる。 このようなテンプレートを作成する最も簡単な方法は、カスタマイズインターフェイスを使用することです。例えば下記のTODOはtodo.orgファイルに配置される。詳細は[org-captureをカスタマイズして、すばやくメモを取る方法 | 趣味に生きる。](https://www.5ing-myway.com/org-capture/)。
```lisp
(setq org-capture-templates
      '(("t" " Task/TODO")
        ("tt" " Task(Scheduled)" entry (file+headline "~/Documents/org/task.org" "")
         "** TODO %?\n SCHEDULED: %^t \n" :prepend t)
        ("td" " Todo" entry (file+headline "~/Documents/org/todo.org" "")
         "** TODO %?\n %U %i")
        ("td" " 調査" entry (file+headline "~/Documents/org/todo.org" "")
         "** 調査 %?\n %U %i")
        
        ("c" " Memo from clipboard")
        ("cm" " Memo" plain (file "~/Documents/org/memo.org")
         "** MEMO %?\n%U %i%x")
        ("cl" " linux Memo" plain (file "~/Documents/org/LinuxMemo.org")
         "** LinuxMEMO %?\n%U %i%x")
        ("cj" " JS Memo" plain (file "~/Documents/org/JSMemo.org")
         "** JSMEMO %?\n%U %i%x")
        ("ce" " Emacs Memo" plain (file "~/Documents/org/EmacsMemo.org")
         "** EmacsMEMO %?\n%U %i%x")
        ("cn" " Note" plain (file "~/Documents/org/note.org")
         "** NOTE %?\n%U %i%x")
        ("cs" " Scrap" plain (file "~/Documents/org/scrap.org")
         "** NOTE %?\n%U %i%x")
        
        ("s" " Scrap" plain (file "~/Documents/org/scrap.org")
         "** Scrap %x" :immediate-finish t)
        
        ("m" " Memo")
        ("mm" " Memo" plain (file "~/Documents/org/memo.org")
         "** MEMO %?\n%U %i")
        ("ml" " linux Memo" plain (file "~/Documents/org/LinuxMemo.org")
         "** LinuxMEMO %?\n%U %i")
        ("mj" " JS Memo" plain (file "~/Documents/org/JSMemo.org")
         "** JSMEMO %?\n%U %i")
        ("me" " Emacs Memo" plain (file "~/Documents/org/EmacsMemo.org")
         "** EmacsMEMO %?\n%U %i")
        ("mn" " Note" plain (file "~/Documents/org/note.org")
         "** NOTE %?\n%U %i")))

```
下記のキーバインドはキャプチャ、アジェンダを設定している。
```lisp
:bind (("C-c a" . org-agenda) ("C-c c" . org-capture))
```
- org-agenda
![[Pasted image 20240923081107.png]]

- org-capture
  キャプチャテンプレートメニューを表示します。 テンプレートが定義されている場合（キャプチャテンプレートを参照）、これらのテンプレートを選択するか、新しいOrgアウトラインノードをデフォルトテンプレートとして使用します。 テンプレートをターゲットファイルに挿入し、この新しいノードに絞られた間接バッファに切り替えます。 その後、必要な情報を挿入することができる。
  ![[Pasted image 20240923081212.png]]

`C-s` ->  `M-j` 検索語にカーソルのワードを挿入
##### mozc
日本語環境
- Install
```
# Download packages from https://github.com/phoepsilonix/mozc/releases
wget https://github.com/phoepsilonix/mozc/releases/download/v2.30.5595.102-ubuntu-noble-with-jp-dict/emacs-mozc-bin_2.30.5544.102+dfsg-2.2build1.1_amd64.deb
wget 
https://github.com/phoepsilonix/mozc/releases/download/v2.30.5595.102-ubuntu-noble-with-jp-dict/emacs-mozc_2.30.5544.102+dfsg-2.2build1.1_amd64.deb
```
- [emacs-mozc-bin_2.30.5544.102+dfsg-2.2build1.1_amd64.deb](https://github.com/phoepsilonix/mozc/releases/download/v2.30.5595.102-ubuntu-noble-with-jp-dict/emacs-mozc-bin_2.30.5544.102+dfsg-2.2build1.1_amd64.deb)
  mozc_emacs_helperなど
- [emacs-mozc_2.30.5544.102+dfsg-2.2build1.1_amd64.deb](https://github.com/phoepsilonix/mozc/releases/download/v2.30.5595.102-ubuntu-noble-with-jp-dict/emacs-mozc_2.30.5544.102+dfsg-2.2build1.1_amd64.deb)
  mozc.elなど
```lisp init.el
;;  F12 でトグルします。
(let ((key "<f12>"))
  (require 'mozc)
  (global-set-key (kbd key) 'toggle-input-method)
  (define-key mozc-mode-map (kbd key) 'toggle-input-method))
(setq pgtk-use-im-context-on-new-connection nil)
(setq default-input-method 'japanese-mozc)
```

```lisp init.el
(leaf mozc
   :ensure t
   :bind (("<hiragana-katakana>" . toggle-input-method)
          ("<henkan>" . toggle-input-method))
   :config
   (setq default-input-method "japanese-mozc")
   (setq mozc-helper-program-name "mozc_emacs_helper")
   (setq mozc-leim-title "♡かな")
   (set-cursor-color "#BD93F9")
   (add-hook 'input-method-activate-hook
 	    (lambda() (set-cursor-color "#CC3333")))
   (add-hook 'input-method-inactivate-hook
   	    (lambda() (set-cursor-color "#BD93F9")))
   ;; Confirmed immediately
   (define-key mozc-mode-map "," '(lambda () (interactive) (mozc-insert-str "、")))
   (define-key mozc-mode-map "." '(lambda () (interactive) (mozc-insert-str "。")))
   (define-key mozc-mode-map "?" '(lambda () (interactive) (mozc-insert-str "？")))
   (define-key mozc-mode-map "!" '(lambda () (interactive) (mozc-insert-str "！")))
   (defun mozc-insert-str (str)
     "If punctuation marks, immediately confirm."
     (mozc-handle-event 'enter)
     (toggle-input-method)
     (insert str)
     (toggle-input-method))
 
   ;; Key-chord measures
   (defadvice toggle-input-method (around toggle-input-method-around activate)
     "Input method function in key-chord.el not to be nil."
     (let ((input-method-function-save input-method-function))
       ad-do-it
       (setq input-method-function input-method-function-save)))
 
   :init
   (leaf mozc-cand-posframe :ensure t
     :when window-system
     :require t
     :config
     (setq mozc-candidate-style 'posframe)))
 
 
 (leaf mozc-tool-setting
   :config
   :bind (
          ("<f7>" . select-mozc-tool)
          ("<f8>" . my:mozc-word-regist))
   :init
   (defun select-mozc-tool ()
     "Select mozc tool command."
     (interactive)
     (counsel-M-x "my:mozc "))
 
   (defun my:mozc-config-dialog ()
     "Run the mozc-tool in the background."
     (interactive)
     (compile "/usr/lib/mozc/mozc_tool --mode=config_dialog"))
 
   (defun my:mozc-dictionary-tool ()
     "Run the mozc-tool in the background."
     (interactive)
     (compile "/usr/lib/mozc/mozc_tool --mode=dictionary_tool"))
 
   (defun my:mozc-word-regist ()
     "Run the mozc-tool in the background."
     (interactive)
     (compile "/usr/lib/mozc/mozc_tool --mode=word_register_dialog"))
 
   (defun my:mozc-hand-writing ()
     "Run the mozc-tool in the background."
     (interactive)
     (compile "/usr/lib/mozc/mozc_tool --mode=hand_writing")))
```