# Notion用 天気ウィジェット

気象庁の予報データで、7日間の天気・最高/最低気温・降水確率を表示します。`index.html` 1ファイルで動き、APIキーは不要です。

## セットアップ

1. 公開リポジトリに `index.html` と `README.md` をアップロードする。
2. Settings → Pages で「Deploy from a branch」、`main` の `/(root)` を選んで保存する。
3. 次のURLをNotionに貼り、「埋め込みを作成」を選ぶ。

```
https://ユーザー名.github.io/リポジトリ名/?area=130000&sub=44132
```

## 地域の指定

| 指定 | 内容 | 省略時 |
|---|---|---|
| `area` | 府県の番号（[area.json](https://www.jma.go.jp/bosai/common/const/area.json) の `offices`） | 130000（東京都） |
| `sub` | 気温の地点コード | 最初の地点 |

地点コードは `https://www.jma.go.jp/bosai/forecast/data/forecast/{area}.json` の気温（`temps`）の `area.code` です。例：東京 `44132`（`area=130000`）、大阪 `62078`（`area=270000`）。

## データ

- 予報：[気象庁ホームページ](https://www.jma.go.jp/bosai/forecast/)の天気予報を加工して作成
- アイコン：気象庁ホームページの画像
- 天気コードの対応表：[aoirint_jmapy](https://github.com/aoirint/aoirint_jmapy)（2024年時点）
- 祝日：[holidays-jp](https://holidays-jp.github.io/)

## 注意

- 予報のJSONは正式なAPIではないため、予告なく変わる可能性があります。
- 発表時刻によっては、値が `-` になります。
- 週間予報にない地点は、先の日の気温が `-` になります。
- 地域によっては、地点と天気の区域が正しく対応しないことがあります。
