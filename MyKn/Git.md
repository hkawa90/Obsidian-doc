- [Gitでローカルリポジトリを作成して、後にリモートリポジトリへ反映する #Git - Qiita](https://qiita.com/ta1m1kam/items/26c29cb0fcdb0c05d396)

```
git clone --depth 1 https://github.com/vitest-dev/vitest.git
```

### branch
```
git checkout master
git checkout -b 作成するブランチ名
```
### main へmerge
```
git checkout main
git merge ブランチ
git push origin main
```
### default branch をmainに
```
git config --global init.defaultBranch main
```

### Git grep
リポジトリ内をgrepできる

## Settings

### Local settings

```
sudo apt install git
git config --global user.name [名前]
git config --global user.email [メールアドレス]
```

## Github settings

- [GitHubにGPG鍵を登録してみた #GnuPG - Qiita](https://qiita.com/shotakaha/items/65a708f96edbe948eb79)
- [【超シンプルに】UbuntuでGithubにSSHで接続する](https://zenn.dev/v22uta/articles/038036c4b0c686)

```
# Create SSH Key on Ubuntu
ssh-keygen -t ed25519 -C "Githubに登録したemailアドレス"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/kawa90/.ssh/id_ed25519):
Created directory '/home/kawa90/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/kawa90/.ssh/id_ed25519
Your public key has been saved in /home/kawa90/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:KE2DbVtFOHA1NEMK6PuB+R8AEXJohHBi6/0QTytK++Q hideo.90.kawamura@gmail.com
The key's randomart image is:
+--[ED25519 256]--+
|+++.+oo..*X      |
|oo+o.+ ooo +     |
| o oo.= o.       |
|. . ==.=         |
| o +.*= S        |
|. o B...         |
| o . + ..        |
|  +   o  .       |
|   E   ..        |
+----[SHA256]-----+
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
Enter passphrase for /home/kawa90/.ssh/id_ed25519:
Identity added: /home/kawa90/.ssh/id_ed25519 (hideo.90.kawamura@gmail.com)

cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJz5yUIXfmESXwNNhaUYnf527X56hpGtmHKnZUNRtzMq hideo.90.kawamura@gmail.com

# Create GPG key
gpg --full-generate-key
gpg (GnuPG) 2.4.4; Copyright (C) 2024 g10 Code GmbH
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Please select what kind of key you want:
   (1) RSA and RSA
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
   (9) ECC (sign and encrypt) *default*
  (10) ECC (sign only)
  (14) Existing key from card
Your selection? 9
Please select which elliptic curve you want:
   (1) Curve 25519 *default*
   (4) NIST P-384
   (6) Brainpool P-256
Your selection? 1
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 0
Key does not expire at all
Is this correct? (y/N) y

GnuPG needs to construct a user ID to identify your key.

Real name: Hideo Kawamura
Email address: hideo.90.kawamura@gmail.com
Comment: UM690_WSL2
You selected this USER-ID:
    "Hideo Kawamura (UM690_WSL2) <hideo.90.kawamura@gmail.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O

                                ┌──────────────────────────────────────────────────────┐
                                │ Please enter the passphrase to                       │
                                │ protect your new key                                 │
                                │                                                      │
                                │ Passphrase: ________________________________________ │
                                │                                                      │
                                │       <OK>                              <Cancel>     │
                                └──────────────────────────────────────────────────────┘
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: directory '/home/kawa90/.gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as '/home/kawa90/.gnupg/openpgp-revocs.d/9E1ABFE62CE07F3CEE3598B27580431A013A3681.rev'
public and secret key created and signed.

pub   ed25519 2024-09-16 [SC]
      B0D44B0A88EBB7EED1D9BAC59C2B79E5F52096F9
uid                      Hideo Kawamura (UM690_WSL2) <hideo.90.kawamura@gmail.com>
sub   cv25519 2024-09-16 [E]
# List existing key
gpg --list-secret-keys --keyid-format=long
gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
/home/kawa90/.gnupg/pubring.kbx
-------------------------------
sec   ed25519/9C2B79E5F52096F9 2024-09-16 [SC]
      B0D44B0A88EBB7EED1D9BAC59C2B79E5F52096F9
uid                 [ultimate] Hideo Kawamura (UM690_WSL2) <hideo.90.kawamura@gmail.com>
ssb   cv25519/7B715BF83E56C518 2024-09-16 [E]
# ↑ KeyID 9C2B79E5F52096F9
gpg --armor --export 9C2B79E5F52096F9
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEZuf0+hYJKwYBBAHaRw8BAQdAqNCnu6BP04UuCzjwxsVQRpyI13ONFOMy4TDm
yWOoCVq0OUhpZGVvIEthd2FtdXJhIChVTTY5MF9XU0wyKSA8aGlkZW8uOTAua2F3
YW11cmFAZ21haWwuY29tPoiTBBMWCgA7FiEEsNRLCojrt+7R2brFnCt55fUglvkF
Ambn9PoCGwMFCwkIBwICIgIGFQoJCAsCBBYCAwECHgcCF4AACgkQnCt55fUglvnh
6wD/bf0eWEZgt565u10RnIaslIWvWr53BVFmW4eNkaOZTaoBAP8bgHm8rq+LwZwU
/WCx2R6NencQiTYubRufoPhbP/QIuDgEZuf0+hIKKwYBBAGXVQEFAQEHQL44T/FA
thpVSUJZT1OdnlloZAU9bWcO5EW5NNbmSFY7AwEIB4h4BBgWCgAgFiEEsNRLCojr
t+7R2brFnCt55fUglvkFAmbn9PoCGwwACgkQnCt55fUglvl+QwD+NMbIE+WXOPtD
mc5oUXK1rW2t8rd+PNuPFX3fpyelc5kA/27d9QxMtK2Zp+LxulnkbU4QlSlwvyF2
aSBbMLTiIB4N
=XL//
-----END PGP PUBLIC KEY BLOCK-----

```

### [ローカルでホストされているコードを GitHub に追加する - GitHub Docs](https://docs.github.com/ja/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)

```shell
git branch -M main
git remote add origin REMOTE-URL
# Check remote repo
git remote -v
git push origin main
```

## Tips
- [Git リポジトリの履歴を完全に削除して新しく始める方法](https://zenn.dev/uruhayato373/articles/aac0a697fb790e)

- [Gitのコミットログを修正する方法 #Git - Qiita](https://qiita.com/unaginokabayaki/items/32447c1e36f4103281c2)
- [開発でよく使うgitコマンドをユースケースごとに並べます #Git - Qiita](https://qiita.com/bamboo-nova/items/1bd2732a3ad4b9cabd43)
- [セマンティック バージョニング 2.0.0 | Semantic Versioning](https://semver.org/lang/ja/)
- [Gitのコミットメッセージの書き方（2023年ver.）](https://zenn.dev/itosho/articles/git-commit-message-2023)
- [GitHub Actions で簡単にバージョン番号付きリリースとリリースノートを作成する方法](https://zenn.dev/kounoike/articles/20220211-easy-generate-release-notes)
	-  [release-drafter/release-drafter: Drafts your next release notes as pull requests are merged into master.](https://github.com/release-drafter/release-drafter)
- [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
	- [見やすく意味のあるコミットメッセージを効率的に書く方法](https://zenn.dev/y16ra/articles/23c06e672091af)
## Github Pages

1. Upload web site files.
2. Select Settings.
   ![[Pasted image 20241005194840.png]]
3. Select Pages.
   ![[Pasted image 20241005194930.png]]
4. Change branch and push `save` button
   ![[Pasted image 20241005195213.png]]
5. Push save button
6. Click Pages and check url. 
   ![[Pasted image 20241005195636.png]]