# NFR-001: System Response Time

| Field | Value |
|---|---|
| ID | NFR-001 |
| Status | Accepted |
| Priority | Must |
| Category | Performance |
| Owner | TBD |
| Related Requirements | FUN-001, FUN-002, FUN-003, FUN-004 |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Quality Attribute

- Performance

## Requirement

システム全体の主要な操作において、ユーザーが許容できる応答速度を定義する。

## Target

| Metric | Target |
|---|---|
| FUN-001 (Login) Response Time | p95 <= 2s |
| FUN-002 (Logout) Response Time | p95 <= 1s |
| FUN-003 (Object Detection) Processing Time | p95 <= 5s |
| FUN-004 (Display Results) Rendering Time | p95 <= 1s |

## Measurement

- API Gateway および Lambda のメトリクスを使用して、各リクエストのレイテンシを計測する。
- フロントエンドのパフォーマンス計測ツールを使用して、表示時間を計測する。

## Acceptance Criteria

- FUN-001 のログイン処理が 2秒以内に完了すること。
- FUN-002 のログアウト処理が 1秒以内に完了すること。
- FUN-003 の物体検出処理が 5秒以内に完了すること。
- FUN-004 の結果表示が 1秒以内に完了すること。

## Scope

- 対象: システムの主要な機能（ログイン、ログアウト、物体検出、結果表示）
- 対象外: 大容量ファイルのアップロード時間、ネットワーク遅延

## Dependencies

- FUN-001, FUN-002, FUN-003, FUN-004

## Impact

### Application

- フロントエンドのUI/UX設計に影響する。

### Infrastructure

- 推論エンジンの計算リソース（GPU/CPU）の選定に影響する。

### Operations

- パフォーマンス監視の設定が必要。

### Cost

- 高速な応答を実現するためのリソース割り当てにより、コストが増加する可能性がある。

## Verification

- 負荷テストツールを用いて、定義されたターゲット値が達成されていることを確認する。
