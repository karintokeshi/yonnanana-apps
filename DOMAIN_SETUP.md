# yonnanana.com でページを出す手順（案・未実施）

この手順はまだ何も実行していません。かりんさんの「OK」をもらってから進めます。費用はかかりません（GitHub Pages・Cloudflare とも無料プラン）。

## 公開されるもの

| URL | 中身 |
|---|---|
| https://yonnanana.com/ | トップ（アプリの一覧・リンク） |
| https://yonnanana.com/privacy/ | プライバシーポリシー（今の文面のまま） |
| https://yonnanana.com/support/ | サポート・お問い合わせ（新規） |
| https://yonnanana.com/app-ads.txt | AdMob 用 1行 |

`app-ads.txt` の中身：
```
google.com, pub-8079450315844380, DIRECT, f08c47fec0942fa0
```
（pub-8079450315844380 は両アプリの AdMob アプリIDに含まれるパブリッシャーID。秘密情報ではありません）

## おすすめ：今の GitHub Pages のまま、yonnanana.com をつなぐ

理由
- 今のプライバシーポリシー（karintokeshi.github.io/yonnanana-apps/privacy/）はすでにアプリに入っています。同じ場所に独自ドメインを付けると、古いURLは新しいURLへ転送される見込みなので、アプリ側の古いURLも切れません（切り替え後に実際に確認します）。
- 置き場所が1つのままなので、文面が二重にならない。

### 手順（かりんさんがクリックするところ）
1. GitHub でドメインの確認（乗っ取り防止）
   - GitHub 右上アイコン → Settings → Pages → 「Add a domain」に `yonnanana.com`
   - 表示された TXT レコード（名前 `_github-pages-challenge-karintokeshi`、値は画面に出る文字列）を Cloudflare に追加 → GitHub で「Verify」
2. yonnanana-apps リポジトリ → Settings → Pages → Custom domain に `yonnanana.com` を入れて Save
3. Cloudflare → yonnanana.com → DNS → レコードを追加（プロキシは「DNSのみ」＝グレーの雲）

| 種類 | 名前 | 内容 |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | karintokeshi.github.io |
| TXT | _github-pages-challenge-karintokeshi | （GitHubの画面に出る値） |

   すでに @ や www に別のレコード（Cloudflare の仮ページなど）があれば、それは消してから追加します。メール用のレコード（MX など）があれば触りません。
4. 数分〜24時間後、GitHub の Pages 設定で「Enforce HTTPS」にチェック
5. このブランチを main にマージ（app-ads.txt・サポートページが公開される）

### 切り替え後にやること
- アプリの購入画面・設定のプライバシーポリシーURLを `https://yonnanana.com/privacy/` に変更（両アプリのスレッドで）
- App Store Connect の各アプリ：
  - マーケティングURL：`https://yonnanana.com/`（AdMob はこの欄のドメインで app-ads.txt を探します）
  - サポートURL：`https://yonnanana.com/support/`
  - プライバシーポリシーURL：`https://yonnanana.com/privacy/`
- AdMob → アプリ → app-ads.txt で「更新を確認」（反映まで最大24時間。ストア公開後に確認できる）

## 別案：Cloudflare Pages に移す
- Cloudflare → Workers & Pages → 作成 → GitHub の yonnanana-apps をつなぐ → カスタムドメインに yonnanana.com
- 今のページは Jekyll（GitHub が自動で組み立てる形式）なので、Cloudflare 側で組み立て設定を足すか、普通のHTMLに作り直す必要があります。
- 古い github.io のURLは転送されず、別に残ります（GitHub Pages を止めるとアプリ内の古いURLが切れる）。
- 無料枠内です。手間が増えるわりに得が少ないので、今回はおすすめしません。
