# データ出典・ライセンス（R2.16-review.1）
2027-01-02。非公式・無料の評価用。アプリ内の設定 > アプリ情報にも掲載。

| 対象 | 出典・利用条件 |
|---|---|
| 登録情報 `catalog.json` | [国土交通省「道の駅」登録一覧](https://www.mlit.go.jp/road/Michi-no-Eki/list.html)（2026-09-04）を名称・市町村・登録情報に抽出、既存ID付与。 [公共データ利用規約 PDL 1.0・個別条件](https://www.mlit.go.jp/link.html)。jp-rs-29-017の市町村を奈良市へ訂正。実在駅のlat/lonはnull。 |
| 独立座標DB `coordinates.odbl.json` | © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) ／ [道の駅ノート](https://michinoeki.puchi-tool.com/about/)（OSM照合・抽出）／ みちめぐり・村上徹（既存ID照合・加工）。[取得元](https://michinoeki.puchi-tool.com/search-index.json)、取得日2027-01-02、OSM抽出日未確認。 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)・[原文](ODbL-LICENSE.txt)。 |
| 架空4地点・ラリー2種 | 独自作成、試用専用。実在施設・実ラリーではない。 |
| 背景地図 | [国土地理院](https://maps.gsi.go.jp/development/ichiran.html)（追加出典・[測量成果利用手続](https://www.gsi.go.jp/LAW/2930-index.html)）、© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)、[VersaTiles](https://versatiles.org/terms/)。地図パック非同梱。 |
| 独自コード | [MIT](LICENSE)。上記データ及び第三者ライブラリにMITを適用しない。 |
| PMTiles JS | BSD-3-Clause（[ライセンス](PMTiles-LICENSE.txt)）。 |

## ODbLデータの入手と分離
[coordinates.odbl.json](coordinates.odbl.json) は派生座標DB全体（1,165件）であり追加費用なくダウンロードできる。配布ZIP・GitHub Pages版に付属し、単体HTMLでも設定 > アプリ情報のJSON保存ボタンで同じ全件データを取得できる。station_id で登録情報と実行時照合する。座標未収録69駅はnullとし、P35、GeoNLP、マッハーツール、旧福井県座標を補完に使わない。座標は代表点で、開業・移転・入口・現地精度は未保証。個人記録・架空ラリーは座標DBとは別。AI用施設リストJSONも実在駅座標を含まず、座標が必要な場合は独立JSONを取得してID照合する。座標DBおよびその派生DBの再利用・公開はODbLの条件に従う。登録情報・MITコード等のそれぞれの条件は維持する。

地図表示・画像出力には出典を表示する。地理院地図の画像の公開・再配布は測量成果利用手続に留意。
