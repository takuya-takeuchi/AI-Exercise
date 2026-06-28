# NFR-XXX: <Title>

## Metadata

| Field | Value |
|---|---|
| ID | NFR-XXX |
| Status | Draft / Proposed / Accepted / Rejected |
| Priority | Must / Should / Could / Won't |
| Category | Performance / Availability / Reliability / Scalability / Security / Privacy / Observability / Maintainability / Operability / Compatibility / Cost / Compliance |
| Owner | TBD |
| Related Requirements | TBD |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Quality Attribute

この要件が対象とする品質特性を記載する。

例:

- Performance
- Availability
- Observability
- Maintainability

## Requirement

この非機能要件を自然文で記載する。

例:

本番環境の主要APIは、通常負荷時に p95 500ms 以内で応答すること。

## Target

達成すべき数値目標または判定基準を記載する。

| Metric | Target |
|---|---|
| TBD | TBD |

例:

| Metric | Target |
|---|---|
| API response time | p95 <= 500ms |
| Measurement window | 直近24時間 |
| Environment | production |

## Measurement

この要件をどのように測定するかを記載する。

例:

- APMでAPIレイテンシを計測する
- CIの負荷テストで確認する
- 本番メトリクスでp95を確認する

## Acceptance Criteria

- TBD
- TBD
- TBD

## Scope

この要件の対象範囲を記載する。

例:

- 対象: 認証済みユーザー向け主要API
- 対象外: AI推論処理本体、バッチ処理、管理者向けレポート生成

## Dependencies

この要件が依存する他の要件、ADR、外部条件を記載する。

- TBD

## Impact

### Application

- TBD

### Infrastructure

- TBD

### Operations

- TBD

### Cost

- TBD

## Verification

この要件を満たしていることを確認する方法を記載する。

| Method | Description |
|---|---|
| Test | TBD |
| Review | TBD |
| Monitoring | TBD |

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| TBD | TBD | TBD |

## Out of Scope

この要件に含めないことを明記する。

- TBD

## Notes

補足事項を記載する。

- TBD

## Open Questions

| ID | Question | Owner | Due Date | Resolution |
|---|---|---|---|---|
| OPN-XXX | TBD | TBD | TBD | TBD |