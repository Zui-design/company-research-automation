# パフォーマンスの最適化

## モデルの選び方

**Haiku**（Sonnet の9割の能力、費用は3分の1）：
- 頻繁に呼び出す軽いエージェント
- ペアプログラミングとコード生成
- マルチエージェント構成の作業担当エージェント

**Sonnet**（コーディングに最適なモデル）：
- 主な開発作業
- マルチエージェントの流れのとりまとめ
- 複雑なコーディング

**Opus**（最も深く考える）：
- 複雑な設計判断
- 最大限の推論が必要な場面
- 調査と分析

## コンテキストウィンドウの管理

次の作業では、コンテキストウィンドウの残り2割を使わないようにします。
- 大規模なリファクタリング
- 複数ファイルにまたがる機能の実装
- 複雑な相互作用のデバッグ

コンテキストの残量にあまり左右されない作業：
- 1ファイルだけの編集
- 独立したユーティリティの作成
- ドキュメントの更新
- 単純なバグ修正

## 拡張思考とプランモード

Claude Code では、適応的な推論によって、タスクごとにどれだけ考えるかをモデルが選びます。
Fable モデル、Sonnet 5 以降、Opus 4.7 以降では、決まったトークン数の予算ではなく effort（推論の強さ）で調整します。使えるレベルはモデルによって異なります。

思考の調整方法：
- **effort**：セッション中は `/effort`、起動時は `--effort <level>`、または `CLAUDE_CODE_EFFORT_LEVEL`。モデルごとのレベルは `~/.claude/settings.json` の `modelSettings` に保存します。古いユーザー単位の `effortLevel` は Opus 5.5 以降のモデルには効きません。
- **切り替え**：Option+T（macOS）/ Alt+T（Windows/Linux）、または設定の `alwaysThinkingEnabled`。ただし Opus 5.5、Sonnet 5.5、Fable モデルでは思考を無効にできません。
- **固定予算**：適応的推論のモデルでは、Claude Code は正の値の `MAX_THINKING_TOKENS` を無視します。Opus 4.6 や Sonnet 4.6 で固定予算を使うには、`CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` を設定して `MAX_THINKING_TOKENS` を指定します。
- **詳細表示モード**：Ctrl+O で思考の内容を表示

使える設定は [Claude Code のモデル設定](https://code.claude.com/docs/en/model-config#adjust-effort-level) と [環境変数](https://code.claude.com/docs/en/env-vars) を参照してください。

深い推論が必要な複雑なタスクでは：
1. `/effort high` など、使える範囲で高い effort を選ぶ
2. **プランモード**を有効にして、筋道を立てて進める
3. 何度か批判的に見直して、分析を深める
4. 役割を分けたサブエージェントで、多様な視点を取り入れる

## ビルドの問題解決

ビルドが失敗したら：
1. **build-error-resolver** エージェントを使う
2. エラーメッセージを分析する
3. 少しずつ直す
4. 直すたびに確認する
