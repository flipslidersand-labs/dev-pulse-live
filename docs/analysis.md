# 分析: dev-pulse-live

- 更新日: 2026-12-27
- 対象: `e40f0a6`
- 結論: 良い点は、受信から画面表示まで作られ CI が通ること。弱点は、10-11 以降デプロイが 10 回続けて失敗していること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。公開先の画面、Fly.io の状態、GitHub API の実際の応答は見ていません。コードも動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- `main` にマージしても、本番に反映されたと考えない。`.github/workflows/deploy.yml` の実行結果を確かめる。このファイルは CI の結果を待たずに `main` への push で動く。
- イベントの取り込みを直すときは、入口が 2 つあることを前提にする。`lib/dev_pulse_live/activity_feed/poller.ex` と `github/client.ex` が定期取得、`webhook_controller.ex` と `github/event_parser.ex` が Webhook。片方だけ直して終わりにしない。
- 変更を終えるときは `mix precommit` を通す(`AGENTS.md`)。`client_test.exs` の入力は手書きなので、テストが通っても GitHub の実際の応答に合うとは限らない。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 進み方 | 注意 | コミットは 29 件。`lib`・`priv`・`assets` を最後に変えたのは 2026-08-21。その後は文書・CI・設定の手入れ。open の Issue と PR は 0 件 |
| 運用と監視 | 悪い | Deploy は全 17 回で成功 6、失敗 11。最後の成功は 09-10 で、10-11 から 12-26 まで 10 回続けて失敗。12-26 の失敗はトークンの検証エラー(R1) |
| 正しく動くか | 注意 | 12-26 の `main` の CI は成功し、テストのファイルは 11 本ある。ただしポーラーのテストは無く、同じイベントを重ねて保存する作りになっている(R2) |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 画面・Webhook の受信・定期取得・テストがそろっている。最後に成功した 09-10 の後、`lib`・`priv`・`assets` に変更は無い。
- まとめる材料: 1 つの画面と 1 つのテーブルの小さなアプリで、コード 2094 行(`metrics.csv`)。まとめ先の候補は未確認。
- archive の材料: 機能の追加は 2026-08 で止まり、予定も無い(README)。デプロイの失敗が 2 か月以上そのままになっている。
- 決めるのに要る事実: 公開先が今も動いているか、誰かが見ているか、Fly.io の費用がかかっているか。どれも未確認。

## 改善点

### R1 失敗し続けているデプロイを、直すか止めるか決める

- 優先: 高
- 観点: 運用と監視
- 状態: 未着手
- 根拠: `gh run list --workflow deploy.yml` で、10-11 以降の 10 回がすべて失敗。実行 51950964596(12-26)のログは `flyctl deploy` で `invalid token: ... missing third-party discharge token`。それより前の 9 回の原因はログを見ていないので未確認
- 直し方: まず持ち主に、公開を続けるかを確かめる。続けるなら、持ち主が `FLY_API_TOKEN` を発行し直して secret を更新し、Deploy を再実行する。続けないなら `.github/workflows/deploy.yml` を外し、README の「Deployed on Fly.io」の行を直す。AI はトークンの値を扱わない
- 完了条件: 最新の `main` の Deploy が成功している。または `deploy.yml` が無く、README が公開していないことを述べている
- Issue: なし

### R2 ポーラーが同じイベントを何度も保存しないようにする

- 優先: 中
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `github/client.ex` は応答の全件を毎回変換し、GitHub のイベント ID と `created_at` を使わない。`occurred_at` は取得した時刻になる。`events/events.ex` の `create_event` は単純な insert で、migration に一意の索引は無い。ETag は `poller.ex` のメモリにだけあるので、再起動すると同じ一覧をもう一度入れる。新しいイベントが 1 件増えて一覧が返ったときも、前の分まで入る。画面の一覧と当日の件数が実際より増える(コードからの読み取り。実行では未確認)
- 直し方: migration で `github_events` に外部 ID の列と一意の索引を足し、ポーラーはイベント ID を入れて `on_conflict: :nothing` で保存する。`occurred_at` は `created_at` から作る。重複で保存しなかった行は broadcast しない(`:nothing` でも `{:ok, ...}` が返る)。同じ出来事が Webhook と定期取得の両方から届く場合は、この列だけでは防げないので、扱いを PR に書く
- 完了条件: 同じ応答をポーラーに 2 回与えるテストで、行の数が増えない。保存した `occurred_at` が入力の `created_at` と一致する。`mix test` が通る
- Issue: なし

### R3 定期取得で push と PR が表示できるかを、実際の応答の形で確かめる

- 優先: 低
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `github/client.ex` は `payload["commits"]` が空の PushEvent を捨て、PR の題と URL を `payload["pull_request"]` の `title`・`html_url` から取る。GitHub の Events API はこれらの項目を省くようになった可能性がある(記憶にもとづく。今回は外部を見ていないので未確認)。テストは項目がある手書きの入力だけを使う
- 直し方: GitHub の公式の説明と実際の応答で、項目の有無を確かめる。無ければ、足りない情報の取り方を `client.ex` に足す。応答の形を写すときは、リポ名や利用者名を架空の値に置き換える
- 完了条件: 実際の応答と同じ形の入力を使うテストがあり、push と PR が題と URL 付きで取り込まれる
- Issue: なし
