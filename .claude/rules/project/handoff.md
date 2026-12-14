# セッションの引き継ぎ（tasks.json / progress.md）

セッションをまたいで作業を続けるためのルールです。
ECC の `common/hooks.md` にある TodoWrite は「1セッション内」の進み具合の管理です。このファイルは「次のセッションへの引き継ぎ」だけを扱います。

## ファイルの役割

| ファイル | 中身 | 書き方 |
|----------|------|--------|
| `tasks.json` | やること一覧と状態 | 構造化データ。状態と根拠を更新する |
| `progress.md` | 作業の記録と次の一手 | 追記のみ。新しい記録を上に足す |
| `evals/acceptance.md` | 完成条件 | ユーザーの承認なしに変えない |

## セッション開始時

1. `progress.md` の最新の記録を読む
2. `tasks.json` で `in_progress` のタスクを確認する
3. `git log --oneline -10` で、記録より後の変更がないか確かめる

## 作業中・終了時

- 着手したタスクの `status` を `in_progress` にする
- 完了にするのは、`evals/acceptance.md` の該当基準を満たす証拠（PR、実行結果、スプレッドシートの行など）を `evidence` に書けるときだけ
- 終了時に `progress.md` へ1件追記する：日付、やったこと、未完了のこと、次の一手
- 新しく見つけた課題は `tasks.json` に `todo` で追加し、`source` に見つけた場所を書く

## ユーザーの承認が必要な操作

- タスクの削除（不要になったものは `status` を `dropped` にし、`notes` に理由を書く）
- タスクの `acceptance`（参照する完成条件）の書き換え
- `evals/acceptance.md` の基準の追加・変更・削除

## tasks.json の項目

| 項目 | 意味 |
|------|------|
| `id` | `T-001` 形式。再利用しない |
| `title` | やること |
| `status` | `todo` / `in_progress` / `done` / `dropped` |
| `acceptance` | 対応する完成条件の番号（例：`["C1"]`）。なければ空配列 |
| `source` | タスクの出どころ（README の節、ファイル名など） |
| `evidence` | 完了の証拠（PR の URL など）。未完了なら空文字 |
| `notes` | 補足 |
