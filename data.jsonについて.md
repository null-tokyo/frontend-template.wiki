# Settings
## Base
サイト共通の内容を設定する。
ページごとの設定がない場合はBaseが採用される

## Pages
各ページごとの設定がされる

## Properties
### url
サイトのURLを設定します。

### title
サイトのタイトルを設定します。トップページ以外は以下の形式になります。
```js
pages.title + base.separator + base.title
```

### separator


# Sample
```json
{
    "base": {
        "url": "//example.com",
        "title": "サイトのタイトル",
        "separator": " | ", 
        "description": "ディスクリプション",
        "ogType": "website",
        "ogLocale": "ja_JP",
        "twType": "summary",
        "twSite": "@account"
    },
    "pages": {
        "index": {
            "title": "TOPページ",
            "description": "TOPページのディスクリプション",
            "keywords": "TOPページのキーワード"
        },
        "about": {
            "url": "/about",
            "title": "ABOUT",
            "description": "ABOUTのディスクリプション",
            "keywords": "ABOUTページのキーワード"
        }
    }
}
```