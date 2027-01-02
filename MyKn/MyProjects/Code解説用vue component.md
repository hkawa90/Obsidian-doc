ソースコードにannoationを付与して、annotatationでtooltipで補足内容等を表示する
- [zhan-huang/text-annotator-v2: A JavaScript library for locating and annotating plain text in HTML](https://github.com/zhan-huang/text-annotator-v2)
- [Tippy.js - Tooltip, Popover, Dropdown, and Menu Library](https://atomiks.github.io/tippyjs/)

```ts
import './style.css'
import typescriptLogo from './typescript.svg'
import { setupCounter } from './counter'
import TextAnnotator from 'text-annotator-v2'
import tippy from 'tippy.js'
import 'tippy.js/dist/tippy.css';

document.querySelector<HTMLDivElement>('#app')!.innerHTML = `
  <div id="content">
    <p><i>JavaScript</i> is the <b>world's most popular programming language</b>.</p>
    <p><i>JavaScript</i> is the programming language of the Web. JavaScript is easy to learn.</p>
  </div>
`

setupCounter(document.querySelector<HTMLButtonElement>('#counter')!)

// create an instance of TextAnnotator by passing the html to be annotated
const contents = document.getElementById('content')
if (contents) {
  console.log("annoated...", contents.textContent)
  const annotator = new TextAnnotator(contents.innerHTML)
  // search for text "JavaScript is the programming language of the Web." within the HTML
  const annotationIndex = annotator.search('JavaScript')
  console.log("annotationIndex:", annotationIndex)
  // annotate the text if finding it
  if (annotationIndex !== -1) {
    if (contents) {
      console.log("an:", annotator.annotate(annotationIndex))
      contents.innerHTML = annotator.annotate(annotationIndex)
      const tippyI = tippy('.annotation', {
        content: `現在のブラウザではES Modulesを利用できます。「Can I Use…」によると、利用可能なブラウザのバージョンは以下の通りです。
iOS Safari 10.1以上（2017年3月リリース）\n
macOS Safari 10.3以上（2017年3月リリース）\r\n
Chrome 61以上（2017年8月リリース）\n
Edge 16以上（2017年10月リリース）\n
Firefox 60以上（2018年5月リリース）`,
      });
    }
  }
}
```

title: 
text:
code:
anno: [
{
"word": "hoge",
"contents": "hoge-----"
}
]
```yaml
---
Annotated Code: 
- title: "タイトルです"
  text: "こんにちは\n世界"
  code: "main() {}"
  annotation: 
  - word: "js"
    contents: "ii"
  - word: "js"
    contents: "ii"
- title: "タイトルです"
  text: "こんにちは\n世界"
  code: "main() {}"
  annotation: 
  - word: "js"
    contents: "ii"
  - word: "js"
    contents: "ii"
```

```yaml
text1: |- 
  吾輩は猫である 
  名前はまだ無い
```
