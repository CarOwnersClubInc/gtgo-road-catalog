# GTGO Road Catalog

日本のドライブ向け道路カタログ（区間 / 道 / 立ち寄りスポット）を、版ごとに Releases で配布しています。GTGO アプリが実際に使っているものと**同一の成果物**です。

- **ダウンロード**: <https://github.com/CarOwnersClubInc/gtgo-road-catalog/releases>
- **案内ページ**: <https://gtgo.app/ja/data>
- リリースタグ: `road-catalog-<version>`

版と収録件数は、各版のリリースに同梱された `README.md` と `manifest.json` にあります。

## ライセンス

**このデータベースは Open Database License (ODbL) 1.0 の下で提供されます。**
<https://opendatacommons.org/licenses/odbl/1-0/>

告知と帰属表記の全文は [`LICENSE`](./LICENSE) を参照してください。派生データベースを作った場合、それもまた ODbL 1.0 または互換ライセンスの下に置く必要があります（ODbL §4.4）。

## 出典

- **OpenStreetMap**（ODbL 1.0）— 道路の形状・名称・立ち寄りスポット
- **「国土数値情報（道路データ）」（国土交通省）N13・2024 年度版**（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）— 道路幅員。GTGO が加工して利用しています
- **「交通規制情報」（公益財団法人日本道路交通情報センター）**（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.ja)）— 制限速度。GTGO が加工して利用しています。出典: <https://www.jartic.or.jp/service/opendata/>
- **「令和3年度 全国道路・街路交通情勢調査」（国土交通省）**（[公共データ利用規約（第1.0版）](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0)）— 制限速度。GTGO が加工して利用しています。出典: <https://www.mlit.go.jp/road/census/r3/>

```
© OpenStreetMap contributors ／「国土数値情報（道路データ）」（国土交通省）を加工して作成
「交通規制情報」（公益財団法人日本道路交通情報センター）を加工して作成
「令和3年度 全国道路・街路交通情勢調査」（国土交通省）を加工して作成
```

> ⚠️ **GT スコアおよび幅員区分の判定は、上記データを GTGO が独自に加工・算出したものであり、国土交通省および OpenStreetMap が作成または保証するものではありません。**
> ⚠️ GT Score and road width classification are independently processed and calculated by GTGO from the data above. They are neither created nor endorsed by MLIT or OpenStreetMap.
> ⚠️ **制限速度は、上記データを GTGO が独自に加工・算出したものであり、公益財団法人日本道路交通情報センターおよび国土交通省が作成または保証するものではありません。**
> ⚠️ Speed limits are independently processed and calculated by GTGO from the data above. They are neither created nor endorsed by 公益財団法人日本道路交通情報センター (Japan Road Traffic Information Center) or MLIT.

## 収録ファイル

各リリースに次の 6 ファイルが入っています（リポ直下にはカタログ本体を置いていません）。

| ファイル | 内容 |
|---|---|
| `sections.jsonl.gz` | 区間（gzip 圧縮された JSON Lines・UTF-8） |
| `roads.jsonl.gz` | 道（同上） |
| `spots.jsonl.gz` | 立ち寄りスポット（同上） |
| `manifest.json` | カタログ版と件数 |
| `LICENSE` | ODbL 1.0 の告知と帰属表記 |
| `README.md` | その版の README（版・件数入り） |

## 問い合わせ

<https://gtgo.app/ja/data>
