---
tags:
  - Windows_Programming
---


## API Hook
- 関数アドレスを自身の関数のアドレスに置き換えてしまう
	- [APIフック (Cライブラリ関数やWindowsAPIの書き換え) と、その応用例 #C++ - Qiita](https://qiita.com/kobake@github/items/8d3d3637c7af0b270098)
	- [プログラミング::API Hook](http://jackseven.s22.xrea.com/programming/apihook.html)
	- [IAT書き換えによるAPIフックをやってみる - ももいろテクノロジー](https://inaz2.hatenablog.com/entry/2015/08/10/193103)
	- [function hooking - primitive: blog](https://i-saint.hatenablog.com/entry/2013/07/19/205539)
	- [IAT Hookをやってみる - Snoozy](https://snoozy.hatenablog.com/entry/2020/03/28/001631)
	- [アレ用の何か](https://hp.vector.co.jp/authors/VA050396/tech_08.html)
	- [インポートアドレステーブルと API フック - Windows 徹底解説 - Web/DB プログラミング徹底解説](https://www.keicode.com/windows/win09.php)
	- [IAT hook](https://dali-mrabet.github.io/blog/iat-hook/index.html)

![[Pasted image 20240926224656.png]]
- [Detailed Guide of PE Structure for Reversers | by Jasem Al-Sadi | Medium](https://medium.com/@jasemalsadi/understanding-pe-file-for-reversers-9aa3b59ab13c)

### Message Hook #Win32API 
- SetWindowsHookExにてメッセージフックする。

## Articles
- [【コピペで使える】C#からKey Hookでキー入力を取得する | 初学者DIYプログラミング入門](https://resanaplaza.com/2022/12/31/%e3%80%90%e3%82%b3%e3%83%94%e3%83%9a%e3%81%a7%e4%bd%bf%e3%81%88%e3%82%8b%e3%80%91c%e3%81%8b%e3%82%89key-hook%e3%81%a7%e3%82%ad%e3%83%bc%e5%85%a5%e5%8a%9b%e3%82%92%e5%8f%96%e5%be%97%e3%81%99%e3%82%8b/)
- [Classic DLL injection via SetWindowsHookEx. Simple C++ malware. - cocomelonc](https://cocomelonc.github.io/tutorial/2021/11/25/malware-injection-7.html)
- [Implementing Global Injection and Hooking in Windows – m417z / blog – A Blog About Stuff](https://m417z.com/Implementing-Global-Injection-and-Hooking-in-Windows/)
- [DLL Injection | Red Team Notes](https://www.ired.team/offensive-security/code-injection-process-injection/dll-injection)
- [Windowsのキーボードフックの最小サンプル #C# - Qiita](https://qiita.com/okuhiiro/items/ab768819fe47c0ebba78)
- [ゼロから作るRPA　その１の１　マウス動作記録編（概要解説） #C++ - Qiita](https://qiita.com/yasunari_matsuo/items/b1e56ad06c6a7843dfae)
- [ゼロから作るRPA　その１の２　マウス動作記録編（フック用DLL） #C++ - Qiita](https://qiita.com/yasunari_matsuo/items/a1d294f09ac21e9508b6)
	- global hook sample
- [フックの使用 - Win32 apps | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/winmsg/using-hooks)
- [グローバルフックを利用して常時 マウスポインタのスクリーン座標を取得する - C#プログラミング | iPentec - ペンギンが目印の技術情報サイト](https://www.ipentec.com/document/csharp-get-mouse-pointer-screen-position-using-global-hook)
- [Windowsのフックのはまりどころ備忘録 #C# - Qiita](https://qiita.com/kob58im/items/df01765c5059f725174c)
- [SetWindowsHookExを使ったDLLインジェクション](https://gist.github.com/ry0kvn/38f23a322f51c76c566a1158cc373350)
- [C言語でDLL Injectionを体験する（Windows環境）｜ぴちゅ](https://note.com/pichu_kawaii/n/n0685395ccca1)
- [Explore DLL Injection Methods with SetWindowsHookEx | Infosec](https://www.infosecinstitute.com/resources/reverse-engineering/using-setwindowshookex-for-dll-injection-on-windows/)
- [Using SetWindowsHookEx for DLL Injection on Windows - Protean Security](https://www.proteansec.com/reverse-engineering/using-setwindowshookex-for-dll-injection-on-windows/)

- [DLLインジェクションを学ぶためのオンラインパッチの実験 #Windows - Qiita](https://qiita.com/h-hata/items/03a912bc3126750c351d)
	- `git clone https://github.com/h-hata/dllinjection.git`
- [DLLサイドローディング攻撃：アンチウイルスの検知を回避する仕組みと手法について解説](https://nikkeimatome.com/?p=40987)
- [LoadLibrary,CreateRemoteThreadを使ったDLL Injectionをやってみる - Snoozy](https://snoozy.hatenablog.com/entry/2019/12/22/195234)
- [GitHub - math314/DotNetInjection: .netアプリケーションの関数を実行時に置き換えるプログラム](https://github.com/math314/DotNetInjection)
- [IAT書き換えによるAPIフックをやってみる - ももいろテクノロジー](https://inaz2.hatenablog.com/entry/2015/08/10/193103)
- 

## Code
- [DrNseven/SetWindowsHookEx-Injector: SetWindowsHookEx Injector](https://github.com/DrNseven/SetWindowsHookEx-Injector)
- [proteansec/visual-studio-projects: Holds all simple Visual Studio programs that I've created over the years.](https://github.com/proteansec/visual-studio-projects)
	- dllInject / setwindowhookex