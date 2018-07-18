# Base
サイト共通の内容を設定する。
ページごとの設定がない場合はBaseが採用される

# Pages
各ページごとの設定がされる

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