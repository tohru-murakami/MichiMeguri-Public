# みちめぐり — MichiMeguri R2.16-review.1

道の駅・スタンプラリーを巡るための無料・非商用・非公式 Web アプリ（評価用）。[GitHub Pages版](https://tohru-murakami.github.io/MichiMeguri/) または配布ZIPを展開して `index.html` を開く。背景地図の利用には通信または適法に取得した地図パックが必要。

- 国土交通省2026-09-04登録一覧の実在1,234駅。OSM由来の代表点1,165駅、座標未収録69駅。入口・現況・営業は未保証。
- 4架空地点・2架空ラリーは機能評価専用。実際のラリー情報、個人情報、行政界、地図パックは同梱しない。個人の実記録を評価版に入力しない。
- 既存施設IDを維持。登録情報の `catalog.json` の実在駅のlat/lonはnull。独立した `coordinates.odbl.json` の `station_id` と施設IDで照合する（単体HTMLは両データを独立して内蔵）。
- 座標は © OpenStreetMap contributors / ODbL 1.0。道の駅ノート（OSM照合・抽出）、みちめぐり（ID照合・加工）。全派生DBを [JSON](coordinates.odbl.json) で提供。設定 > アプリ情報からも保存できる。P35等の旧座標での補完なし。
- 独自コードはMIT。第三者資料とODbL座標DBはMIT対象外。詳細は [出典・利用条件](DATA_LICENSES.md)、[ODbL原文](ODbL-LICENSE.txt)、[MIT](LICENSE)、[PMTiles](PMTiles-LICENSE.txt)。
