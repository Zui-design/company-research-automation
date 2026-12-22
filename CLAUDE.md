# CLAUDE.md

このファイルは目次です。詳細は各ファイルに書き、ここには書きません（200行未満を保ちます）。

## このリポジトリ

就職活動の企業研究を自動化する n8n ワークフロー（Claude API × Tavily × Google Sheets）。
概要・処理の流れ・セットアップは [README.md](README.md) を参照。

| ファイル | 中身 |
|----------|------|
| `company-research-automation.json` | 本体のワークフロー（企業提案 → 検索 → 分析 → シート出力） |
| `edinet-ir-analysis.json` | EDINET 連携のワークフロー。README のとおり廃止済みの機能 |

## セッションの始めと終わり

1. [progress.md](progress.md) の最新の記録を読む
2. [tasks.json](tasks.json) で作業中のタスクを確認する
3. 終わるときは両方を更新する

ルール：[.claude/rules/project/handoff.md](.claude/rules/project/handoff.md)

## 完成の判定

企業調査の出力は [evals/acceptance.md](evals/acceptance.md) の基準で判定します。
基準の変更とタスクの削除は、ユーザーの承認を得てから行います。

## 共通ルール（ECC）

`.claude/rules/` 配下は Claude Code が自動で読み込みます。ここでは場所だけ示します。

| ファイル | 内容 |
|----------|------|
| [coding-style.md](.claude/rules/ecc/common/coding-style.md) | イミュータブル、KISS/DRY/YAGNI、ファイルの大きさ |
| [development-workflow.md](.claude/rules/ecc/common/development-workflow.md) | 調査 → 計画 → TDD → レビュー → コミット |
| [git-workflow.md](.claude/rules/ecc/common/git-workflow.md) | コミットメッセージ、PR の手順 |
| [testing.md](.claude/rules/ecc/common/testing.md) | TDD、カバレッジ80% |
| [code-review.md](.claude/rules/ecc/common/code-review.md) | レビューの場面と重大度 |
| [security.md](.claude/rules/ecc/common/security.md) | 秘密情報の扱い、コミット前のチェック |
| [agents.md](.claude/rules/ecc/common/agents.md) | エージェントの使い分け |
| [hooks.md](.claude/rules/ecc/common/hooks.md) | フック、権限、TodoWrite |
| [patterns.md](.claude/rules/ecc/common/patterns.md) | リポジトリパターン、API 応答の形式 |
| [performance.md](.claude/rules/ecc/common/performance.md) | モデルの選び方、コンテキスト管理 |

`.claude/rules/ecc/` は公式 ECC の翻訳です。このプロジェクト独自のルールは `.claude/rules/project/` に置きます。

## このプロジェクトで特に守ること

- テストやレビューは、変更箇所の分を1回、最後に全体を1回。頼まれたことだけをやり、気づいた点は最後に一覧にする。ECC ルールとぶつかる場合はこちらを優先（[verification.md](.claude/rules/project/verification.md)）
- API キーをワークフローの JSON に直接書かない。n8n の認証情報（Credentials）に登録する（README「セットアップ」）
- 書き出した JSON をコミットする前に、認証情報の ID とスプレッドシート ID が伏せてあるか確認する
