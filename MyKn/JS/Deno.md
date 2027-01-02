## Package registry
- [JSR: the JavaScript Registry](https://jsr.io/)

### API
#### Stdin/Stdout
[【Deno1.19】Denoのストリーム3種と入出力インターフェース #JavaScript - Qiita](https://qiita.com/access3151fq/items/c99f92c380372cfecdae)
```ts
for await (const chunk of Deno.stdin.readable) {
  console.log(chunk); //=> 細切れになったデータがUint8Arrayで流れてくる
}
```

### Tips
- [Making Scripts Executable With a Hashbang (Shebang) | Deno Docs](https://docs.deno.com/runtime/tutorials/hashbang)

### Examples

- [Deno by Example](https://docs.deno.com/examples/)
- [【Deno1.19】Denoのストリーム3種と入出力インターフェース #JavaScript - Qiita](https://qiita.com/access3151fq/items/c99f92c380372cfecdae)

## Emacs support

- [mgmarlow/deno-ts-mode: Emacs major mode for Deno](https://github.com/mgmarlow/deno-ts-mode?tab=readme-ov-file)
	- rootにdeno.json([deno.json and package.json](https://docs.deno.com/runtime/fundamentals/configuration/))を作成しておく
	- elgotの設定をする([emacsのlanguage serverをEglotに乗り換える - みつきんのメモ](https://mickey-happygolucky.hatenablog.com/entry/2024/03/17/101554))
	- M-x treesit-install-language-grammer
	- type `typescript`
	- type `ttps://github.com/tree-sitter/tree-sitter-typescript`
	- put deno.json file to root directory of deson project.