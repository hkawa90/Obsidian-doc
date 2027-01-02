- [AstroでMarkdownファイルをhtmlとしてレンダリングしたい #astro - Qiita](https://qiita.com/hoppy_hoda_0616/items/6ee644761b8d6f10802d)
- [【Astro】rehype (remark) プラグインを自作してMarkdown内の内部リンクをカードに変換する](https://pote-chil.com/posts/astro-rehype-plugin)
- [Extending AstroJS Markdown Processing With Remark and Rehype Plugins - DEV Community](https://dev.to/fkurz/extending-astrojs-markdown-processing-with-remark-and-rehype-plugins-m1k)
- [Astro + zenn-markdown-htmlで始める個人ブログ](https://zenn.dev/jy8752/articles/0b842e7f380fb8)
- [mdxファイルから記事ページを自動で出力する Astroを使ってオウンドメディアを作る-3 | Frencel Tech Blog](https://www.frencel.co.jp/techblog/net-solution/2024/08/astro-blog-3/)
- [AstroのMarkdownコンテンツをカスタマイズして分割表示する（ただし非推奨） #astro - Qiita](https://qiita.com/xrxoxcxox/items/9a2b85f55470128e3b8a)
- [Astro の Markdown コンテンツを少し弄ってから \*.astro で描画する | t28.dev](https://t28.dev/scrap/2024-09-07)
  markdownをrenderingされたHTMLベースでページ表示したい場合
- [Astroで動的ルーティングを実現するgetStaticPathsとは？設定方法や使い方を紹介！](https://smootech.net/1a9-p--v-j9o/)
- [【Astro】コンテンツコレクションで記事を管理する](https://www.mt-work.com/blog/post-2/)
- [【Astro】ブログ記事を動的にルーティングする](https://www.mt-work.com/blog/post-3/)

```text title="Static routes"
# Example: Static routes
src/pages/index.astro        -> mysite.com/
src/pages/about.astro        -> mysite.com/about
src/pages/about/index.astro  -> mysite.com/about
src/pages/about/me.astro     -> mysite.com/about/me
src/pages/posts/1.md         -> mysite.com/posts/1
```

```jsx title="src/pages/dogs/[dog].astro"
---
export function getStaticPaths() {
  return [ // 次のコメントのパスへルーティングされる
    {params: {dog: 'clifford'}}, // /dogs/clifford
    {params: {dog: 'rover'}}, // /dogs/rover
    {params: {dog: 'spot'}}, // /dogs/spot
  ];
}

const { dog } = Astro.params;
---
<div>Good dog, {dog}!</div>
```

```jsx
---
export async function getStaticPaths() {
  const pages = [
    {
      slug: undefined,
      title: "Astro Store",
      text: "Welcome to the Astro store!",
    },
    {
      slug: "products",
      title: "Astro products",
      text: "We have lots of products for you",
    },
    {
      slug: "products/astro-handbook",
      title: "The ultimate Astro handbook",
      text: "If you want to learn Astro, you must read this book.",
    },
  ];
  return pages.map(({ slug, title, text }) => {
    return {
      params: { slug },
      props: { title, text },
    };
  });
}

const { title, text } = Astro.props;
---
<html>
  <head>
    <title>{title}</title>
  </head>
  <body>
    <h1>{title}</h1>
    <p>{text}</p>
  </body>
</html>
```

### `Astro.glob()`
`Astro.glob()`は、静的サイトのセットアップに多くのローカルファイルをロードする方法です。
`.glob()`1つのパラメータのみを取ります:インポートするローカルファイルの相対URLグロブ。これは非同期で、一致するファイルからエクスポートの配列を返します。

`.glob()`は、静的に分析可能ではないため、それらを補間する変数または文字列を取ることはできません。(回避策については[、インポートガイド](https://docs.astro.build/en/guides/imports/#supported-values)を参照してください。これは、 が Vite の [`import.meta.glob()`](https://vite.dev/guide/features.html#glob-import) のラッパーであるためです。`Astro.glob()`
Astro.glob()の代替：
```js
Object.values(await import.meta.glob('../pages/post/*.md', { eager: true }));
```

Astroファイルはページを表示する
```html
// このファイルをsrc/pages/blogsにindex.astroとして配置すると、`http://localhost:4321/blogs`をアクセスると下記HTMLが表示される
---
---
<html lang="ja">
  <head>
    <title>ホームページ</title>
  </head>
  <body>
    <h1>私のホームページへようこそ！</h1>
  </body>
</html>
```

### `getStaticPaths()`
`.astro`ファイル パスに1 つ以上の[パラメータ](https://docs.astro.build/ja/reference/routing-reference/#params)を持つ単一のページ コンポーネントから、複数の事前レンダリングされたページ ルートを生成する関数。これは、ビルド時に作成されるルート (静的サイト構築とも呼ばれます) に使用します。
```ts title="src/pages/blog/[post].astro"
---
// In 'server' mode, opt in to prerendering:
// export const prerender = true

export async function getStaticPaths() {
  return [
    // { params: { /* required */ }, props: { /* optional */ } },
    { params: { post: '1' } }, // [post] is the parameter
    { params: { post: '2' } }, // must match the file name
    // ...
  ];
}
---
<!-- Your HTML template here. -->
```
#### params
`params`返される配列内の各オブジェクトのキーは、Astro`getStaticPaths()`に構築するルートを指示します。

このキーは、`params`コンポーネント ファイル パスで定義されたパラメータと一致する必要があります。各オブジェクトの値は、`params`ページ名で使用されるパラメータと一致する必要があります`params`。は URL にエンコードされるため、値としてサポートされるのは文字列のみです。
例えば、src/pages/posts/[id].astroはファイル名にidパラメータを持っています。 この.astroコンポーネント内の以下のgetStaticPaths()関数は、ビルド時にposts/1、posts/2、posts/3を静的に生成するようAstroに指示します。

```ts title="src/pages/posts/[id].astro"
---
export async function getStaticPaths() {
  return [
    { params: { id: '1' } },
    { params: { id: '2' } },
    { params: { id: '3' } }
  ];
}

const { id } = Astro.params;
---
<h1>{id}</h1>
```

生成されるそれぞれのページに追加データを渡すために、getStaticPaths()によって返される配列のそれぞれのオブジェクトにprops値を設定できます。 paramsとは異なり、propsはURLにエンコードされないので、文字列だけに制限されません。 例えば、リモートAPIから取得したデータでページを生成する場合、getStaticPaths()の中で完全なデータオブジェクトをページコンポーネントに渡すことができます。 ページテンプレートはAstro.props.Posts()を使用して各投稿のデータを参照できます。
### コンテンツコレクション
予約されているプロジェクトディレクトリ`src/content`の中にあるトップレベルのディレクトリは、1つの**コンテンツコレクション**を表わします。たとえば`src/content/newsletter`や`src/content/authors`などになります。`src/content`ディレクトリの中に入れられるのは、コンテンツコレクションだけです。このディレクトリは他のものには使えません。
```ts title="src/content/config.ts"
// 1. `astro:content`からユーティリティをインポート
import { defineCollection } from 'astro:content';
// 2. コレクションを定義
const blogCollection = defineCollection({ /* ... */ });
// 3. コレクションを登録するために、単一の`collections`オブジェクトをエクスポート
//    このキーは、"src/content"のコレクションのディレクトリ名と一致する必要があります。
export const collections = {
  'blog': blogCollection,
};
```
#### コレクションスキーマの定義
スキーマは、コレクション内の一貫したフロントマターまたはエントリーデータを強制します。スキーマは、このデータへの参照やクエリが必要なときに、それが予測可能な形で存在することを**保証**します。例えばフロントマターやエントリーデータの形を定義します。ファイルがコレクションスキーマに違反している場合、Astroは役にたつエラーを表示してお知らせします。
```ts title="src/content/config.ts"
// 1. ユーティリティを`astro:content`からインポート
import { z, defineCollection } from 'astro:content';

// 2. 各コレクションに`type`と`schema`を定義
const blogCollection = defineCollection({
  type: 'content', // v2.5.0以降
  schema: z.object({
    title: z.string(),
    tags: z.array(z.string()),
    image: z.string().optional(),
  }),
});

// 3. コレクションを登録するために、単一の`collections`オブジェクトをエクスポート
export const collections = {
  'blog': blogCollection,
};
```
### 動的ルーティング
Astroページファイルのファイル名に動的ルートパラメータを指定すると、ファイルにマッチするページを複数生成できます。たとえば`src/pages/authors/[author].astro`は、ブログの各著者に対してプロフィールページを生成します。`author`は、ページ内からアクセス可能な_パラメーター_となります。
```ts
---
export function getStaticPaths() {
  return [
    {params: {dog: 'clifford'}},
    {params: {dog: 'rover'}},
    {params: {dog: 'spot'}},
  ];
}

const { dog } = Astro.params;
---
<div>いい子だ、{dog}！</div>
```
上のコードにより、`/dogs/clifford`、`/dogs/rover`、`/dogs/spot`という3つのページが生成され、各ページでは対応する犬の名前が表示されます

より柔軟なURLルーティングが必要な場合は、`.astro`ファイル名に[レストパラメーター](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Functions/rest_parameters)（`[...path]`）を使用することで、任意の深さのファイルパスにマッチさせられます。

Auto-generating collections for folders in "src/content/" that are not defined as collections.
This is deprecated, so you should define these collections yourself in "src/content.config.ts".
The following collections have been auto-generated: blog
### Astro5

src/content/blog/に配置されたmdファイルをレンダリング
```ts title="src/pages/[...slug].astro
---
import { type CollectionEntry, getCollection } from 'astro:content';
import BlogPost from '../../layouts/BlogPost.astro';
import { render } from 'astro:content';

export async function getStaticPaths() {
    const posts = await getCollection('blog');
    return posts.map((post) => ({
        params: { slug: post.id },
        props: post,
    }));
}
type Props = CollectionEntry<'blog'>;
const post = Astro.props;
const { Content } = await render(post);
---
<BlogPost {...post.data}>
    <Content />
</BlogPost>
```