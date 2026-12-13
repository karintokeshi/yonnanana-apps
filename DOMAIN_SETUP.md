# peta.yonnanana.com の設定メモ

yonnanana.com のトップ（ぽちっとQRが載っているページ）と yonnanana.com/app-ads.txt は Cloudflare Worker「yonnanana-home」で出しています。こちらは触りません。
ぺたパック・ぺたラボのページは、このリポジトリ（GitHub Pages）から **peta.yonnanana.com** で出します。費用はかかりません。

## 公開されるもの
| URL | 中身 |
|---|---|
| https://peta.yonnanana.com/ | トップ |
| https://peta.yonnanana.com/privacy/ | プライバシーポリシー |
| https://peta.yonnanana.com/support/ | サポート・お問い合わせ |
| https://peta.yonnanana.com/app-ads.txt | AdMob 用1行（yonnanana.com/app-ads.txt と同じ内容） |

古いURL（karintokeshi.github.io/yonnanana-apps/…）は peta.yonnanana.com へ転送されます。

## Cloudflare の DNS（2026-12-13 追加済み）
| 種類 | 名前 | 内容 | プロキシ |
|---|---|---|---|
| TXT | _github-pages-challenge-karintokeshi | GitHub のドメイン確認コード | DNSのみ |
| CNAME | peta | karintokeshi.github.io | DNSのみ（オレンジの雲にしない） |

## GitHub
- アカウント設定 → Pages → Verified domains：yonnanana.com（確認済み）
- yonnanana-apps → Settings → Pages → Custom domain：peta.yonnanana.com、Enforce HTTPS にチェック
- `CNAME` ファイル：peta.yonnanana.com（消さない）

## App Store Connect に入れるURL
- マーケティングURL：`https://yonnanana.com/`（AdMob はこの欄のドメインで app-ads.txt を探します）
- サポートURL：`https://peta.yonnanana.com/support/`
- プライバシーポリシーURL：`https://peta.yonnanana.com/privacy/`

## AdMob
パブリッシャーID pub-8079450315844380 の行は yonnanana.com/app-ads.txt に出ています。ストア公開後、AdMob → アプリ → app-ads.txt で「更新を確認」（反映まで最大24時間）。
