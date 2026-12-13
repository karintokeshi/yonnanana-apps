---
layout: default
---

# {{ site.title }}

{{ site.operator }} が提供するアプリのご案内ページです。

## アプリ

- {{ site.studio_name }}（iPhone・iPad）
- {{ site.editor_name }}（iPhone・iPad）

## ご案内

- [サポート・お問い合わせ]({{ '/support/' | relative_url }})
- [プライバシーポリシー]({{ '/privacy/' | relative_url }})（{{ site.studio_name }}・{{ site.editor_name }} 共通）

## お問い合わせ

{% if site.contact_url != "" %}[お問い合わせフォーム]({{ site.contact_url }}){% else %}<a href="mailto:{{ site.contact }}">{{ site.contact }}</a>{% endif %}
