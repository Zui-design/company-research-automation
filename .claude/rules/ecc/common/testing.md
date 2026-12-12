# テストの要件

## テストカバレッジは最低80%

テストの種類（すべて必須）：
1. **単体テスト**：個々の関数、ユーティリティ、コンポーネント
2. **結合テスト**：API のエンドポイント、データベース操作
3. **E2E テスト**：重要なユーザー操作の流れ（フレームワークは言語ごとに選ぶ）

## テスト駆動開発

必ずこの手順で進めます。
1. 先にテストを書く（RED）
2. テストを実行する：失敗するはず
3. 最小限の実装を書く（GREEN）
4. テストを実行する：成功するはず
5. リファクタリングする（IMPROVE）
6. カバレッジを確認する（80%以上）

## テストが失敗したときの対処

1. **tdd-guide** エージェントを使う
2. テスト同士が影響し合っていないか確認する
3. モックが正しいか確認する
4. テストではなく実装を直す（テストが間違っている場合を除く）

## エージェントの支援

- **tdd-guide**：新機能では指示を待たずに使う。テストを先に書くことを徹底させる

## テストの構成（AAA パターン）

テストは「準備（Arrange）→ 実行（Act）→ 検証（Assert）」の構成を基本にします。

```typescript
test('calculates similarity correctly', () => {
  // 準備
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // 実行
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // 検証
  expect(similarity).toBe(0)
})
```

### テストの名前

何を確かめるテストかが分かる、説明的な名前にします。

```typescript
test('returns empty array when no markets match query', () => {})
test('throws error when API key is missing', () => {})
test('falls back to substring search when Redis is unavailable', () => {})
```
