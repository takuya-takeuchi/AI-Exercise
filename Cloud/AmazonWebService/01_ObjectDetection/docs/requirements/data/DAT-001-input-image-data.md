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

* データは永続化されず、メモリ内または一時的な処理プロセス内でのみ保持される。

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
| Deleted | プロセス終了時 |

## Retention

* データは永続化されないため、保持ポリシーは適用されない。
