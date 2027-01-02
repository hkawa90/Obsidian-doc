- - [hkawa90](https://github.com/hkawa90)/- [astro-starlight-obsidian-template](https://github.com/hkawa90/astro-starlight-obsidian-template)で`Use this template`をクリック/Create a new repositoryを選択

1. Githubの環境変数を設定
	- 環境名productionの変数名 VLT_REPOSITORY
     リポジトリ名を設定する hkawa90/Obsidian-sample-vaults
    - 環境名productionの変数名 VAULT
      ObsidianのVault名を入力する
    - 環境名productionの変数名 TITLE
```js
const siteName = process.env.CONFIG_SITE_NAME || "";
const baseName = process.env.CONFIG_BASE_NAME || "";
const vaultName = process.env.CONFIG_VAULT_NAME || "VAULT";
const titleName = process.env.CONFIG_TITLE_NAME || "TITLE";
```

2. favicon.svgの設定
3.  index.mdxの設定
4. Pagesa設定
5. 

Error: 9 [ERROR] [starlight-obsidian-plugin] The provided vault path is not a valid Obsidian vault directory and does not include an '.obsidian/app.json' file.

![[Pasted image 20241009202943.png]]
![[Pasted image 20241009203002.png]]
![[Pasted image 20241009203220.png]]
![[Pasted image 20241009203248.png]]

![[Pasted image 20241009203327.png]]
![[Pasted image 20241009203356.png]]

![[Pasted image 20241009203415.png]]
![[Pasted image 20241009203647.png]]
![[Pasted image 20241009204029.png]]![[Pasted image 20241009204615.png]]
![[Pasted image 20241009204633.png]]


![[Pasted image 20241009204721.png]]
![[Pasted image 20241009204740.png]]
![[Pasted image 20241009204755.png]]
