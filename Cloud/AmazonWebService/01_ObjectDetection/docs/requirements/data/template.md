# DAT-XXX: <Title>

| Field                               | Value                                  |
| ----------------------------------- | -------------------------------------- |
| Status                              | Draft / Proposed / Accepted / Rejected |
| Priority                            | Must / Should / Could / Won't          |
| Related Functional Requirements     | FUN-XXX                                |
| Related Security Requirements       | SEC-XXX                                |
| Related Non-Functional Requirements | NFR-XXX                                |
| Related ADR                         | ADR-XXX                                |
| Related Design                      | `docs/design/xxx.md`                   |
| Related Tests                       | `tests/...`                            |

## Data Description

このデータが何を表すかを記載する。

例:

このデータは、アプリケーションが扱う主要な論理データを表す。
DBテーブル、APIレスポンス、フロントエンド表示用DTOの詳細ではなく、アプリケーション上の意味と制約を定義する。

## Logical Fields

このデータが論理的に持つべき項目を記載する。
ここではDBカラム名やAPIレスポンス形式を確定しない。

| Field | Description |
| ----- | ----------- |
| TBD   | TBD         |

## Constraints

このデータに関する論理制約を記載する。

例:

* 必須項目が欠けているデータは有効なデータとして扱わない
* 他ユーザーのデータに紐づく情報を参照できない
* 具体的なDB制約、インデックス、APIスキーマは設計書で定義する

## Storage Requirement

このデータを永続化する必要があるかを記載する。

例:

このデータは永続化が必要である。

ただし、具体的な保存方式、DBテーブル、カラム、インデックスは `docs/design/database.md` で定義する。

または:

このデータは永続化しない。
必要に応じてメモリ上または一時的な処理結果として扱う。

## Interface Requirement

このデータをAPI、フロントエンド、外部システムに提供する必要があるかを記載する。

例:

このデータはAPI経由でフロントエンドに提供される。

ただし、APIレスポンス形式、DTO、JSONスキーマ、表示用の派生項目は `docs/design/api.md` または関連する画面設計で定義する。

## Ownership and Access

このデータの所有者とアクセス範囲を記載する。

| Item          | Value                              |
| ------------- | ---------------------------------- |
| Owner         | User / Organization / System / TBD |
| Tenant Scope  | User / Organization / Global / TBD |
| Read Access   | TBD                                |
| Create Access | TBD                                |
| Update Access | TBD                                |
| Delete Access | TBD                                |

## Lifecycle

このデータのライフサイクルを記載する。

| Stage   | Description |
| ------- | ----------- |
| Created | TBD         |
| Updated | TBD         |
| Deleted | TBD         |

## Retention

このデータの保存期間や削除方針を記載する。

| Item               | Policy |
| ------------------ | ------ |
| Retention Period   | TBD    |
| User Deletion      | TBD    |
| Automatic Deletion | TBD    |
| Backup Retention   | TBD    |

## Privacy and Security Notes

このデータに関するプライバシー・セキュリティ上の注意を記載する。

* TBD

## Related Data

他のデータ要件との関係を記載する。

| Related Data | Relationship |
| ------------ | ------------ |
| DAT-XXX      | TBD          |

## Acceptance Criteria

このデータ要件を満たしたと判断する条件を記載する。

* 論理項目が定義されている
* 主要な制約が定義されている
* 永続化の要否が定義されている
* APIやフロントエンドへの提供要否が定義されている
* アクセス範囲が定義されている
* 未決事項がある場合は Open Questions に記載されている

## Open Questions

| ID      | Question | Owner | Due Date | Resolution |
| ------- | -------- | ----- | -------- | ---------- |
| OPN-XXX | TBD      | TBD   | TBD      | TBD        |

## Notes

補足事項を記載する。

* TBD