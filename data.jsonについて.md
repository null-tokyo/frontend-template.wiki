#About
data.jsonはサイト内のメタ情報を設定するためのファイルです。設定については以下を参照してください。

# Settings
## Base
サイト共通の内容を設定します。
ページごとの設定がない場合はBaseの内容が採用されます。

## Pages
各ページごとのメタ設定をすることができます。
`_template.ejs`

## Properties

### url
サイトのURLを設定します。URLは以下の形式で設定されます。
```js
base.url + pages[id].url
```

### title
サイトのタイトルを設定します。トップページ以外は以下の形式になります。
```js
pages[id].title + base.separator + base.title
```

`pages.title`が設定されていない場合は以下の表示になります。
```js
base.title
```

### separator
タイトルとサブタイトルの間に入る文字を設定します。

### description
サイトのディスクリプションを設定します。
ディスクリプションは、Twitter Card, OGPにも採用されます。

### ogType
og:typeを設定します。

### ogLocale
og:localeを設定します。

### twType
Twitter Cardのタイプを設定します。

### twSite
Twitter Cardのサイト用アカウントがあれば設定をします。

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
        },
        "about": {
            "url": "/about",
            "title": "ABOUT",
            "description": "ABOUTのディスクリプション",
        }
    }
}
```