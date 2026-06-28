# Requirements

## Purpose

このドキュメントは、本プロジェクトの要求仕様の入口である。
詳細な要件は `docs/requirements/` 配下に分割して管理する。

## Product Overview

このアプリケーションは、入力した画像に対する物体検出をサービスとして提供することを目的とする。

## Scope

### In Scope

- ユーザー認証
- AI処理
- 結果表示
- Terraformによるインフラ管理

### Out of Scope

- モバイルアプリ
- データ登録
- 複数リージョン構成
- 高度な分析機能

## Requirement Documents

| Document | Description |
|---|---|---|
| `docs/requirements/functional.md` | 機能要件 |
| `docs/requirements/non-functional.md` | 非機能要件 |
| `docs/requirements/data.md` | データ要件 |
| `docs/requirements/security.md` | セキュリティ要件 |
| `docs/requirements/infrastructure.md` | インフラ要件 |
| `docs/requirements/open-questions.md` | 未決事項 |

## Global Constraints

- 重要な設計判断はADRに記録する
- インフラはTerraformで管理する
- 定型操作はJustfileに集約する
- AIはADRと要件に反する実装をしない

## Traceability Policy

各要件には下記のPrefixに従ってIDを付与する。

| 文書       | 3文字ID | ID例       | 備考                           |
| -------- | ----: | --------- | ---------------------------- |
| 機能要件     | `FUN` | `FUN-001` | Functional Requirement       |
| 非機能要件    | `NFR` | `NFR-001` | Non-Functional Requirement   |
| データ要件    | `DAT` | `DAT-001` | Data Requirement             |
| セキュリティ要件 | `SEC` | `SEC-001` | Security Requirement         |
| インフラ要件   | `INF` | `INF-001` | Infrastructure Requirement   |
| 未決事項     | `OPN` | `OPN-001` | Open Question                |
| ADR      | `ADR` | `ADR-001` | Architecture Decision Record |

IDは、ADR、設計書、Issue、テストから参照できるようにする。