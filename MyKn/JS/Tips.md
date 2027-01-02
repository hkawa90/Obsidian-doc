- JavaScriptでスクロールを最下部に移動する方法
https://qiita.com/Kyou13/items/bf9bcfb84431d7545fc2
- Node or browser
```
var isNode = (typeof exports === 'object') ? true : false
```
- UMDはoブラウザとnodeの両方に.対応している

- サロゲートペアに対応した配列化
[JavaScriptでのサロゲートペア文字列のメモ #JavaScript - Qiita](https://qiita.com/YusukeHirao/items/2f0fb8d5bbb981101be0)
```
function stringToArray (str) {
    return str.match(/[\uD800-\uDBFF][\uDC00-\uDFFF]|[^\uD800-\uDFFF]/g) || [];
}

stringToArray('𩸽のひらき'); // => ["𩸽", "の", "ひ", "ら", "き"]
```
- [javascript - How to check whether a script is running under Node.js? - Stack Overflow](https://stackoverflow.com/questions/4224606/how-to-check-whether-a-script-is-running-under-node-js)
- [javascript - How to tell whether running in a browser or in NodeJS? - Stack Overflow](https://stackoverflow.com/questions/26738943/how-to-tell-whether-running-in-a-browser-or-in-nodejs)
```javascript
var isNode = (typeof exports === 'object') ? true: false;
```
- UMDはブラウザとnode.jsで動作する
- random strings
```js
var S="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
var N=16
Array.from(crypto.getRandomValues(new Uint8Array(N))).map((n)=>S[n%S.length]).join('')
```