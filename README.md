# Notion用 天気ウィジェット

気象庁の予報データで、7日間の天気・最高/最低気温・降水確率を表示します。`index.html` 1ファイルで動き、APIキーは不要です。

## セットアップ

1. 公開リポジトリに `index.html` と `README.md` をアップロードする。
2. Settings → Pages で「Deploy from a branch」、`main` の `/(root)` を選んで保存する。
3. 次のURLをNotionに貼り、「埋め込みを作成」を選ぶ。

```
https://ユーザー名.github.io/リポジトリ名/?area=130000&sub=130010
```

## 地域の指定

番号は [area.json](https://www.jma.go.jp/bosai/common/const/area.json) で調べます。

| 指定 | area.jsonの項目 | 省略時 |
|---|---|---|
| `area` | `offices`（府県） | 130000（東京都） |
| `sub` | `class10s`（府県内の地域） | 最初の地域 |

## データ

- 予報：[気象庁ホームページ](https://www.jma.go.jp/bosai/forecast/)の天気予報を加工して作成
- 天気コードの対応表：[aoirint_jmapy](https://github.com/aoirint/aoirint_jmapy)（2024年時点）
- 祝日：[holidays-jp](https://holidays-jp.github.io/)

## 注意

- 予報のJSONは正式なAPIではないため、予告なく変わる可能性があります。
- 発表時刻によっては、値が `-` になります。
- 地域によっては、正しく表示されないことがあります。
