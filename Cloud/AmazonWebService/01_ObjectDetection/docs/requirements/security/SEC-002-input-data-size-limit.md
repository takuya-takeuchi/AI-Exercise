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

* [THR-002-resource-exhaustion-dos](threats/THR-002-resource-exhaustion-dos.md)

## Policy

| Item | Policy |
| ---- | ------ |
| Maximum Image File Size | 10MB |
| Handling of Exceeded Size | Reject request with error |