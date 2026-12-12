# Git の運用

## コミットメッセージの形式
```
<type>: <description>

<optional body>
```

type の種類：feat、fix、refactor、docs、test、chore、perf、ci

注意：ECC が管理するインストールでは `~/.claude/settings.json` に `"includeCoAuthoredBy": false` が設定されるため、既定ではコミットに `Co-Authored-By` 行が付きません。Claude の共同作成者表記を残したい場合は `"includeCoAuthoredBy": true` にするか `attribution` を設定してください。ECC は明示的に設定された値を上書きしません。

## プルリクエストの手順

PR を作るとき：
1. 最新のコミットだけでなく、コミット履歴全体を確認する
2. `git diff [base-branch]...HEAD` ですべての変更を確認する
3. 漏れのない PR の要約を書く
4. TODO 付きのテスト計画を入れる
5. 新しいブランチなら `-u` を付けて push する

> Git 操作の前に行う開発の全工程（計画、TDD、コードレビュー）は
> [development-workflow.md](./development-workflow.md) を参照してください。
