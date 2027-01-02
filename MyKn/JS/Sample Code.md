
JavaScriptで半角を0.5、全角を1で文字数を計算する方法
```
const get2byteLength = (str: string): number => {
  let count: number = 0

  for (let i = 0, len = str.length; i < len; i++) {
    let c = str.charCodeAt(i)

    if (!str[i].match(/\r?\n/g)) { // 改行コード判定
      if (c >= 0x0 && c <= 0x7f) { // 全角半角判定
        count += 0.5
      } else {
        count += 1
      }
    }
  }

  return count
}
```
全角・ 半角判定
```
const str = '半角なのか全角なのかを判断したい文字列';
 
if (str.match(/^[^\x01-\x7E\xA1-\xDF]+$/)) {
  // 全角文字の時の処理を記述
} else {
  // 半角文字の時の処理を記述
}
```