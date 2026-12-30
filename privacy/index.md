---
layout: default
title: プライバシーポリシー
---
{% assign S = site.studio_name %}{% assign E = site.editor_name %}{% assign W = site.web_name %}{% assign OP = site.operator %}

# プライバシーポリシー

<p class="meta">制定日：{{ site.effective_date }}{% if site.updated_date != "" %}　最終改定日：{{ site.updated_date }}{% endif %}</p>

対象：{{ S }}（iPhone・iPad版、Web版）、{{ E }}（iPhone・iPad版）

## 1．iPhone・iPad版

- 作品は、お使いの端末の中に保存します。会員登録はなく、作品を私たちのサーバーに送りません。
- iCloud同期をオンにしたときだけ、作品をあなたの iCloud（Apple）に保存します。私たちは内容を見られません。
- 写真は、あなたが選んだものだけを読み込みます。背景を消すなどの処理は端末の中で行います。
- アンケートの回答とご要望、どの機能を何回使ったかの回数を、私たちに送ります（Google の Firebase と Cloudflare を使います）。作品の内容や、名前・連絡先は入りません。アプリをよくするために使います。
- 無料のときは Google AdMob の広告を出します。あなたに合わせた広告は出さず、広告識別子も使いません。広告のために、端末の情報（IPアドレス・端末の種類・広告の表示やタップなど）が Google に送られます。
- サブスクリプションの支払いは Apple が行います。私たちはお名前やカード情報を受け取りません。Premiumの購入の記録を、RevenueCatで集計します。

## 2．Web版{{ W }}

- ログインしないときは、作品をお使いのブラウザの中に保存します。
- 会員ログイン・クラウド同期を使うときは、メールアドレス（または「Appleでサインイン」の情報）と、同期した作品・利用量を保存します（Google の Firebase を使います）。
- 有料プランの支払いは Stripe で行い、カード情報は私たちのところに保存しません。

## 3．第三者への提供

法令に基づく場合などを除き、本人の同意なく第三者に提供しません。上のサービス（Apple、Google、Cloudflare、Stripe、RevenueCat）は、アプリを動かすために使っています。

## 4．削除

アプリを削除すると、端末の中の作品は消えます（「ファイル」に作ったバックアップは残ります）。iCloud の分は、iPhone の「設定」→ 自分の名前 →「iCloud」から消せます。Web版の会員情報やアンケートの削除は、下までご連絡ください。

## 5．お問い合わせ（開示・削除などのご請求もこちら）

{{ OP }}　{% if site.contact_url != "" %}[お問い合わせフォーム]({{ site.contact_url }}){% else %}<a href="mailto:{{ site.contact }}">{{ site.contact }}</a>{% endif %}
