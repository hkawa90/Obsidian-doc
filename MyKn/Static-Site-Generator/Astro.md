# Astro

DocusaurusだとSVGのハンドリングがうまくいかないのでちょっと寄り道

## Whats

> Astro builds fast content sites, powerful web applications, dynamic server APIs, and everything in-between.

- [Astro](https://astro.build/)
    - [Getting Started 🚀 Astro Documentation](https://docs.astro.build/en/getting-started/)

## Install

### 本体の導入

こちらはデフォルトのthemeの場合。テーマを使いたい場合は次の`テーマの導入へ`。

``` title="nodeは必須"
npm create astro@latest
```

![](/img/docs/install-astro.gif)

### テーマの導入

[Themes | Astro](https://astro.build/themes/)からお好みを選んで、下記の書式でインストールする。

```shell
npm create astro@latest -- --template <EXAMPLE_NAME>
```

もしくは

```shell title="テーマの導入"
npm create astro@latest -- --template <github-username>/<github-repo>
```

例えば、[Astro Big Doc | Astro](https://astro.build/themes/details/astro-big-doc/)を選んだ場合は、`Get started`をクリックして移動したURLは`https://github.com/MicroWebStacks/astro-big-doc`となっているので、以下のようにコマンドを実行すればいい。

```shell
npm create astro@latest -- --template MicroWebStacks/astro-big-doc
```
てんこもりのthemeとして[Getting Started | Starlight](https://starlight.astro.build/getting-started/)がある。
```sh
pnpm create astro --template starlight
```
そのほかTheme:
- [GitHub - onwidget/astrowind: ⭕️ AstroWind: A free template using Astro 4.0 and Tailwind CSS. Astro starter theme.](https://github.com/onwidget/astrowind)
![[Pasted image 20240930222845.png]]
- [GitHub - satnaing/astro-paper: A minimal, accessible and SEO-friendly Astro blog theme](https://github.com/satnaing/astro-paper)
![[Pasted image 20240930222831.png]]
- [GitHub - surjithctly/astroship: Astroship is a starter template for startups, marketing websites, landing pages & blog. Built with Astro & TailwindCSS](https://github.com/surjithctly/astroship)
![[Pasted image 20240930222814.png]]
- [GitHub - saicaca/fuwari: ✨A static blog template built with Astro.](https://github.com/saicaca/fuwari)
![[Pasted image 20240930222757.png]]
- [GitHub - mearashadowfax/ScrewFast: Open-source Astro website template with sleek, customizable TailwindCSS components.](https://github.com/mearashadowfax/ScrewFast)
![[Pasted image 20240930222737.png]]
- [GitHub - themesberg/flowbite-astro-admin-dashboard: Open-source admin dashboard template built with Astro, Flowbite, and Tailwind CSS](https://github.com/themesberg/flowbite-astro-admin-dashboard)
![[Pasted image 20240930222705.png]]
### Next Steps
- Update content
  Edit `src/content/docs/index.mdx` to see this page change.
- Add new content
  Add Markdown or MDX files to `src/content/docs` to create new pages.
- Configure your site
  Edit your `sidebar` and other config in `astro.config.mjs`.
- Read the docs
  Learn more in [the Starlight Docs](https://starlight.astro.build/).

### Plugin
- [HiDeoo/starlight-obsidian: Starlight plugin to publish Obsidian vaults](https://github.com/HiDeoo/starlight-obsidian)
```sh
pnpm add starlight-obsidian
pnpx playwright install --with-deps chromium
```

```js astro.config.mjs
import starlight from '@astrojs/starlight'
import { defineConfig } from 'astro/config'
import starlightObsidian, { obsidianSidebarGroup } from 'starlight-obsidian'

export default defineConfig({
  integrations: [
    starlight({
      plugins: [
        // Generate the Obsidian vault pages.
        starlightObsidian({
          vault: '../path/to/obsidian/vault',
        }),
      ],
      sidebar: [
        {
          label: 'Guides',
          items: [{ label: 'Example Guide', link: '/guides/example/' }],
        },
        // Add the generated sidebar group to the sidebar.
        obsidianSidebarGroup,
      ],
      title: 'My Docs',
      // enだとpagefindで日本語の検索がうまくいかない。
      locales: {
	      root: {
		      label: 'Japanese',
		      lang: 'ja', // IETF BCP-47 language tag
	      }
      }
    }),
  ],
})
```

### Recipes
- [Astro Digital Garden | Astro Digital Garden](https://astro-digital-garden.stereobooster.com/)
	- [stereobooster/astro-digital-garden: Astro digital garden](https://github.com/stereobooster/astro-digital-garden)
### Docker

Dockerを使うなら`host`オプションを追加。

```json title="package.jsonを修正してDockerで使えるようhostオプション追加、あとついでにport番号も変更j"
{
  "name": "my-docs",
  "type": "module",
  "version": "0.0.1",
  "scripts": {
    // highlight-next-line
    "dev": "astro dev --port 3000 --host 0.0.0.0",
```

### Editor

`.astro`ファイルを使うためのVSCodeエクステンションがある。詳しくは、[Astro - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode)参照。

```
ext install astro-build.astro-vscode
```
## 設定
- [設定方法 🚀 Astroドキュメント](https://docs.astro.build/ja/reference/configuration-reference/#%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%80%E3%82%A6%E3%83%B3%E3%81%AE%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3)
- [[2023年6月版]Astro.js 小ネタ集 その2 Markdownの表示カスタマイズいろいろ](https://zenn.dev/asopitech/articles/20230604-012854_1)
- [Astro でコードブロックのシンタックスハイライトをしつつタイトルも付ける | monolithic kernel](https://blog.mono0x.net/2023/07/10/astro-syntax-highlight-with-title/)
## Deploy

[Deploy your Astro Site 🚀 Astro Documentation](https://docs.astro.build/en/guides/deploy/)

## Plugin...

- [kevinzunigacuellar/remark-code-title: 🔌 remark plugin to add titles to code blocks](https://github.com/kevinzunigacuellar/remark-code-title)

## UI Lib
- [Fulldev UI - Astro component and block library, open-source](https://ui.full.dev/)

## Obsidian

- [GitHub - GoyoStach/Obsidian-to-Astro](https://github.com/GoyoStach/Obsidian-To-Astro)
## Resources
- [Astroで爆速Markdownブログ構築](https://zenn.dev/fus1ondev/articles/astro-markdown)
- [Astroを使ってブログサイトを作成する](https://zenn.dev/su_chan/articles/1a478883b39e07)
- [Astro 2.0: Content Collections | How to Code](https://www.howtocode.io/posts/astro/content-collections)
- [Astro Embed | Astro Embed](https://astro-embed.netlify.app/#:~:text=Learn%20how%20to%20configure%20auto-embeds.%20High%20performance,%20rich%20media%20embed)
- [GitHub - AstroNvim/astrocommunity: A community repository of common plugin specifications](https://github.com/AstroNvim/astrocommunity/)
- [Astro UI Framework [Full Book]](https://www.freecodecamp.org/news/how-to-use-the-astro-ui-framework/#:~:text=By%20Emmanuel%20Ohans%20Astro%20is%20a%20new%20UI%20framework%20that's)
- [GitHub - one-aalam/awesome-astro: Curated resources on building sites with Astro, a brand new way to build static and server rendered sites, with cross-framework components, styling and reactive store support.](https://github.com/one-aalam/awesome-astro)
- [Astroの概要と基本的な文法をちょっと理解する](https://zenn.dev/takiko/articles/c28dbe72cfac77)
- [Astro ゆく年くる年](https://zenn.dev/morinokami/articles/astro-2023-2024)
- [Astro + Pagefindでブログに検索機能を実装する](https://zenn.dev/s7/articles/astro-pagefind)
pagefind apiで知りたい単語にかざすとポップアップで検索結果表示。

## Trial

#### Requirement
- public/favicon.svg
  favicon作成サイトとかで作成しておく。
- 

#### Install Astro/Starlight
```shell
pnpm create astro --template starlight
   dir   Where should we create your new project?
   ./astro-starlight-trial
      ◼  tmpl Using starlight as project template

    ts   Do you plan to write TypeScript?
         Yes

   use   How strict should TypeScript be?
         Strict

  deps   Install dependencies?
         Yes

   git   Initialize a new git repository?
         Yes
      ✔  Project initialized!
         ■ Template copied
         ■ TypeScript customized
         ■ Dependencies installed
         ■ Git initialized

  next   Liftoff confirmed. Explore your project!

         Enter your project directory using cd ./astro-starlight-trial
         Run pnpm dev to start the dev server. CTRL+C to stop.
         Add frameworks like react or tailwind using astro add.

         Stuck? Join us at https://astro.build/chat

╭─────╮  Houston:
│ ◠ ◡ ◠  Good luck out there, astronaut! 🚀
╰─────╯
```

#### Install starlight-obsidian

```shell
pnpm add starlight-obsidian
pnpx playwright install --with-deps chromium
```

#### Configuraiton

```js
import starlight from '@astrojs/starlight'
import { defineConfig } from 'astro/config'
import starlightObsidian, { obsidianSidebarGroup } from 'starlight-obsidian'

export default defineConfig({
  site: 'https://hkawa90.github.io', // git hub page url
  base: 'astro-starlight-trial', // repo name
  integrations: [
    starlight({
      plugins: [
        // Generate the Obsidian vault pages.
        starlightObsidian({
          vault: '../path/to/obsidian/vault',
        }),
      ],
      sidebar: [
        {
          label: 'Guides',
          items: [{ label: 'Example Guide', link: '/guides/example/' }],
        },
        // Add the generated sidebar group to the sidebar.
        obsidianSidebarGroup,
      ],
      title: 'My Docs',
    }),
  ],
})
```

- [action/action.yml at main · withastro/action](https://github.com/withastro/action/blob/main/action.yml)
- [pnpm + Astroの構成で、GitHub Pagesにデプロイする自前のGitHub Actionsを設定する #Node.js - Qiita](https://qiita.com/mochi_2225/items/6f4cb5f2b88cf2f2bdba)