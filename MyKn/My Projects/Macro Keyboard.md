
ボタンに文字列を割り当て、キー押下時にKey injectionする。CSS Gridを使ってボタンを配置。
ブラウザ側はボタンイベントをサーバ側に送信、サーバ側(node.js)はイベントからキーイベントを生成する(via PowerShell?)。
APP --- MacroGrid --- MacroButton

### Grid

- [CSS Grid Layout を極める！（基礎編） #CSS3 - Qiita](https://qiita.com/kura07/items/e633b35e33e43240d363)
```html
<div style="display:grid;"> <!-- コンテナ -->
    <div></div> <!-- アイテム-->
    <p></p> <!-- アイテム -->
    <section> <!-- アイテム -->
        <div></div> <!-- これはアイテムではない -->
    </section>
</div>

```

![[Pasted image 20240908230706.png]]

縦横それぞれのトラックの大きさを指定。アイテムの配置を指定。
```css
grid-template-rows: 100px 50px;
grid-template-columns: 150px 1fr;

#item {
    grid-row: 1 / 2;
    grid-column: 2 / 3;
}
```

### See also

- [CSS Grid Layout を極める！（場面別編） #CSS3 - Qiita](https://qiita.com/kura07/items/486c19045aab8090d6d9)

## Emulate keyboard event
[PowerShellでキーボード入力を自動化する方法 | 水戸スヤのSE備忘録](https://mitosuya.net/automation-input-keyboard)
PS:
```powershell
$wsh = New-Object -ComObject WScript.Shell
$wsh.SendKeys('{NUMLOCK}')
```

Sendkey :  [SendKeys Method | Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-xp/aa202943(v=office.10)?redirectedfrom=MSDN)