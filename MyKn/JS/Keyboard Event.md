5- [KeyboardEvent - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent)
- [キーボードイベントの key の値 - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/UI_Events/Keyboard_event_key_values)
- [JavaScript Keyboard Events Explained](https://www.javascripttutorial.net/javascript-dom/javascript-keyboard-events/)

## イベント種類
- keydown
- keypress
- keyup

```js
let msg = document.getDocumentById('#message');

msg.addEventListener("keydown", (event) => {
    // handle keydown
});

msg.addEventListener("keypress", (event) => {
    // handle keypress
});

msg.addEventListener("keyup", (event) => {
    // handle keyup
});
```

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Keyboard Events: Key/Code</title>
</head>
<body>
    <input type="text" id="message">

    <script>
        let textBox = document.getElementById('message');
        textBox.addEventListener('keydown', (event) => {
            console.log(`key=${event.key},code=${event.code}`);

        });
    </script>
</body>
</html>
```

## Library
- [Handling Keyboard Shortcuts in JavaScript](https://openjs.com/scripts/events/keyboard_shortcuts/)
  今日利用可能な多くのJavaScriptライブラリにもかかわらず、JavaScriptアプリにキーボードショートカット(またはアクセラレータ)を簡単に追加できるライブラリを見つけることができません。これは、キーボードショートカットがJavaScriptゲームでのみ使用され、本格的なWebアプリケーションがインターフェイス内を移動するためにキーボードショートカットを使用していないためです。しかし、Google ReaderやGmailなどのGoogleアプリはそれを変えました。そこで、アプリケーションにショートカットを追加するのがはるかに簡単にする関数を作成しました。
- [Mousetrap - Keyboard shortcuts in Javascript](https://craig.is/killing/mice)
  Javascriptでキーボードショートカットを処理するためのシンプルなライブラリ。  
- [GitHub - RobertWHurst/Keystrokes](https://github.com/RobertWHurst/Keystrokes)
  キーストロークは、関数をキーやキーコンボにバインドするための使いやすいライブラリです。これは、ブラウザ以外の環境でも、任意のTypeScriptまたはJavaScriptプロジェクトで使用できます。

## Tools
- [Key.js \ JavaScript keyboard event key codes & key identifiers](https://keyjs.dev/#keyboard-events-inspector)
- [Keyboard Event Viewer](https://w3c.github.io/uievents/tools/key-event-viewer.html)