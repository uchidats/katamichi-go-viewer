# 受付状況の調査（2026-10-06、日本時間）

対象：クラウンクロスオーバー 宮城300わ6652、2026-10-01〜2026-10-06。

## 元サイトとAPIの差

- 元サイト：https://cp.toyota.jp/rentacar/?padid=ag270_fr_sptop_onewayma
- 該当車両は出発／到着の2つの一覧にあり、両方の `service-item__body` に `show-entry-end` クラスがある。
- 車両HTML内に「受付終了」という文字列はない。
- 元サイトのCSS：https://toyota-rentacar.com/wp-content/themes/toyotarentacar/css/style.css?ver=2.0.1.1
- `.service-item__body.show-entry-end::before` の `content:'受付終了'` によって表示される。
- 実APIは `status: "受付中", available: true` を返している。
- APIの `updatedAt` は再取得で `2026-10-05T22:04:21.855Z` から `2026-10-05T22:04:26.712Z` に更新されたが、該当車両の値は変わらなかった。
- 通常URLとキャッシュ回避用クエリを加えたURLの両方で再現した。応答には `Cache-Control: no-cache, no-store, max-age=0, must-revalidate` がある。

上流で受付終了情報がAPIに反映されていないことは確認済み。HTMLの文字列だけを見てCSSクラスを見落としている可能性があるが、GAS内部の実装・キャッシュ処理は未確認。このリポジトリにはGASソースがない。

## ビューア側の変更

変更前はカードの利用可能バッジと「利用可能のみ」の両方が `available` だけを使い、`status` は詳細欄の文字列表示にしか使っていなかった。`status: "受付終了"` や `"期間終了"` と `available: true` が矛盾しても利用可能になっていた。

両方の判定を `isVehicleAvailable` にまとめ、APIで確認済みの受付可能ステータス `"受付中"` かつ `available` が真の場合だけ利用可能とした。終了・不明・欠落したステータスは利用不可。

テストでは対象車両の車種・期間を使用し、終了ステータスと真のフラグの矛盾、ステータス不明、受付中の各パターンについて、バッジ・カード表示・利用可能のみの絞り込みを確認する。

このテストは元サイトの終了状況がAPIに正しく伝わった場合のビューアの判定を検証する。現行APIの `"受付中" / true` を修正するものではない。

## 残る上流修正

GAS側で、各車両のHTMLからタグを除去する前に `service-item__body` の `show-entry-end` クラスを判定し、`status: "受付終了", available: false` にする必要がある。期間終了も必ず利用不可とし、終了情報を受付中のデフォルト値や重複統合で上書きしない。

GASソースの確認・修正・公開後、実APIの対象車両が `"受付終了" / false` になることを再取得で確認する必要がある。
