# claude-code-bridge-articles

パーソナル AI エージェント「Muse」と、手元の Windows PC・Mac で動くローカル Claude Code の連携について書いた、Qiita 記事の原稿置き場です。

## 目的

- クラウドの VM から手元のマシンへ、ポートを公開せずに安全に接続する方法（Tailscale + SSH 鍵認証）をまとめる
- Muse ⇔ Claude Code の指示・報告・記録を GitHub とファイルで回す運用を、再現できる形で残す

## 記事一覧

| # | タイトル | ファイル |
|---|---|---|
| 1 | Claude Code と Muse を Tailscale + SSH でつなぐ、セキュアな開発環境の作り方（Windows / Mac） | [articles/01-tailscale-ssh-secure-env.md](articles/01-tailscale-ssh-secure-env.md) |
| 2 | Muse ⇔ Claude Code の双方向連携を GitHub で回す ― 指令・記録とトークン削減 | [articles/02-github-bidirectional-coordination.md](articles/02-github-bidirectional-coordination.md) |

## 注意

記事中のアドレス・ホスト名・ユーザー名はすべて例（`100.x.x.x` など）です。実際のアドレス、トークン、鍵、パスワードなどは含めていません。
