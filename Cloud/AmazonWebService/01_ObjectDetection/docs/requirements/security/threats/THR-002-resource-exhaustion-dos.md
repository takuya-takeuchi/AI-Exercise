# THR-002: Resource Exhaustion (DoS) via Large File Upload

| Field | Value |
|---|---|
| ID | THR-002 |
| Status | Proposed |
| Severity | High |
| Category | Input Validation |
| Owner | TBD |
| Related Security Requirements | SEC-002 |
| Related Functional Requirements | FUN-003 |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Threat

攻撃者が、極端に巨大な画像ファイルをアップロードすることで、システムのメモリ、ストレージ、または計算リソースを枯渇させ、サービスを停止させる。

## Target

* APIエンドポイント (画像アップロード)
* 画像処理サービス (メモリ/CPU)
* ストレージリソース (一時保存領域)

## Impact

* システムのメモリ、CPU、ストレージが枯渇し、他の正常なリクエストを処理できなくなる。
* サービス全体の可用性が低下、または完全に停止する（DoS状態）。

## Mitigation

* `SEC-002` に定義された入力データサイズ制限を厳格に適用する。
* 画像のアップロード処理において、メモリへの一括読み込みを避け、ストリーム処理を行う。

## Verification

* `SEC-002` で定義された制限を超えるサイズの画像アップロードが拒否されることをテストする。
* 大容量ファイルのアップロード試行時でも、システムのメモリ使用量が一定範囲内に収まっていることを確認する。

## Acceptance Criteria

* 設定されたサイズ制限を超えるリクエストが、適切にエラーとして処理されること。
* 大容量リクエストによるリソース枯渇が、他のリクエストの処理に影響を与えないこと。

## Notes

* TBD