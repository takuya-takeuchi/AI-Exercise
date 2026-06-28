# SEC-002: Input Data Size Limit

| Field | Value |
|---|---|
| ID | SEC-002 |
| Status | Accepted |
| Priority | Must |
| Category | Input Validation |
| Owner | TBD |
| Related Functional Requirements | FUN-003 |
| Related Non-Functional Requirements | TBD |
| Related Data Requirements | DAT-001 |
| Related Infrastructure Requirements | TBD |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Security Requirement

入力データ（画像ファイル）のサイズに対して、上限値を設定しなければならない。

## Background

悪意のある攻撃者が、極端に巨大なファイルをアップロードすることで、システムのメモリ、ストレージ、または計算リソースを枯渇させる攻撃（DoS攻撃の一種）を防ぐ必要がある。

## Scope

### In Scope

* APIエンドポイントへの画像アップロード処理

### Out of Scope

* 内部システム間のデータ転送

## Threats / Risks

* **リソース枯渇攻撃 (DoS)**: 巨大なファイルによるメモリやストレージの占有。

## Threats / Risks

* [THR-002-resource-exhaustion-dos](threats/THR-002-resource-exhaustion-dos.md)

## Mitigation

* **サイズ制限の適用**: APIエンドポイントまたはアップロード処理において、許容される最大ファイルサイズ（例: 10MB）を定義し、それを超えるリクエストは即座に拒否する。
* **ストリーム処理の検討**: 大容量データの処理が必要な場合でも、メモリへの一括読み込みを避け、ストリーム処理を行うことでリソース消費を抑制する。