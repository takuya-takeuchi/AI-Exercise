# DAT-001: Object Detection Input Image Data

| Field                               | Value                                  |
| ----------------------------------- | -------------------------------------- |
| Status                              | Draft                                  |
| Priority                            | Must                                   |
| Related Functional Requirements     | FUN-003                       |
| Related Security Requirements       |                                        |
| Related Non-Functional Requirements |                                        |
| Related ADR                         |                                        |
| Related Design                      | `docs/design/detection.md`             |
| Related Tests                       | `tests/...`                            |

## Data Description

物体検出機能（`FUN-003`）で使用される、入力画像データの論理的な構造を定義する。

## Logical Fields

### Image Data

物体検出の対象となる画像データ。

| Field | Description |
| ----- | ----------- |
| `image_id` | UUID: 画像を一意に識別するID |
| `file_name` | String: 元のファイル名 |
| `content` | Binary: 画像のバイナリデータ |
| `mime_type` | String: 画像のMIMEタイプ (e.g., `image/jpeg`) |
| `dimensions` | Object: 画像の解像度 (`width`, `height`) |

## Constraints

* **Image Format**: JPEG, PNG 形式をサポートすること。

## Storage Requirement

* 入力画像データは、処理後に S3 等のオブジェクトストレージに永続化される。

## Interface Requirement

* このデータは、API（REST/gRPC）経由でフロントエンドおよび外部システムに提供される。

## Ownership and Access

| Item          | Value                              |
| ------------- | ---------------------------------- |
| Owner         | System                             |
| Tenant Scope  | User                               |
| Read Access   | User, System                       |
| Create Access | System                             |
| Update Access | System                             |
| Delete Access | User, System                       |

## Lifecycle

| Stage   | Description |
| ------- | ----------- |
| Created | 画像アップロード時 |
| Updated | なし |
| Deleted | ユーザーによる削除、または保存期間経過時 |

## Retention

| Item               | Policy |
| ------------------ | ------ |
| Retention Period   | 業務要件に基づき設定（例: 30日間） |
| User Deletion      | ユーザーのリクエストに基づき即時削除 |
| Automatic Deletion | 保存期間経過後にバッチ処理で削除 |
| Backup Retention   | バックアップポリシーに従う |
