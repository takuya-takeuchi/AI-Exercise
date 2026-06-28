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