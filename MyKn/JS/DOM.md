## API

|メソッド名|構文|取得|
|---|---|---|
|getElementById()|#sample|ID|
|getElementsByClassName()|.sample|クラス|
|getElementsByTagName()|h1|タグ名|
|querySelector()|複数|[セレクタ](http://d.hatena.ne.jp/keyword/%A5%BB%A5%EC%A5%AF%A5%BF)(単一)|
|querySelectorAll()|複数|[セレクタ](http://d.hatena.ne.jp/keyword/%A5%BB%A5%EC%A5%AF%A5%BF)(すべて)|
|createElement()|"p"|タグ生成|
|remove()|*|要素の削除|
|removeChild()|*|要素の最後を削除|
|appendChild()|*|新しいまたは既存のノードをドキュメントに挿入|
|setProperty()|*|[CSS](http://d.hatena.ne.jp/keyword/CSS)プロパティを指定し更新|
|removeProperty()|*|[CSS](http://d.hatena.ne.jp/keyword/CSS)プロパティを削除|

## Code

NodeをElementにして`querySelectorAll`を呼ぶといった処理
```js
export const getParagraphList = (node: Node): string[] => {
    if (node instanceof Element) {
        // node: Element
        return Array.from(node.querySelectorAll("p")).map(p => p.textContent);
    else {
        // node: Node(not Element)
        throw new Error('Node is not Element');
    }
}
```

