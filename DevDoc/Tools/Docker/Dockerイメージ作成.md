### Dockerfile作成
#### 軽量化イメージ作成
[Dockerイメージ軽量化のアーキテクチャ設計を考える](https://zenn.dev/fuuji/articles/9eb7f2aefcd6c5)を参考にして、ベースのイメージを決定する。

| Image          | 特長               | サイズ                   |
| -------------- | ---------------- | --------------------- |
| **Debian**     | 安定性が高く、パッケージが豊富  | bookworm`（通常版）：約117MB |
| **Alpine**     | 超軽量でリソース効率が高い    | 約7〜8MB前後(not glibc)   |
| **Slim**       | 主要な機能を維持しつつサイズ削減 | bookworm-slim：約74.8MB |
| **Distroless** | OS なしで高セキュリティ    | 数10MB程度               |
### 参考
- [[Dockerfile]]