---
layout: default
title: サポート・お問い合わせ
---
{% assign S = site.studio_name %}{% assign E = site.editor_name %}

# サポート・お問い合わせ

{{ site.operator }} が提供するアプリ「{{ S }}」「{{ E }}」のサポートページです。

## お問い合わせ

ご質問・不具合のご報告は、次の宛先までお送りください。

{% if site.contact_url != "" %}[お問い合わせフォーム]({{ site.contact_url }}){% else %}<a href="mailto:{{ site.contact }}">{{ site.contact }}</a>{% endif %}

### お問い合わせのときに書いていただきたいこと

- アプリの名前（{{ S }} または {{ E }}）
- お使いの端末（例：iPhone、iPad）とiOS・iPadOSのバージョン
- 起きたこと、そのときに行っていた操作

画面のスクリーンショットがあれば、あわせてお送りください。作品の画像そのものを送っていただく必要はありません。

## サブスクリプション（月額プラン）について

購入・更新・解約・返金は、AppleのApp Storeで行われます。解約は、iPhone・iPadの「設定」→ 自分の名前 →「サブスクリプション」から行えます。

## 関連ページ

- [プライバシーポリシー]({{ '/privacy/' | relative_url }})
- [トップページ]({{ '/' | relative_url }})
