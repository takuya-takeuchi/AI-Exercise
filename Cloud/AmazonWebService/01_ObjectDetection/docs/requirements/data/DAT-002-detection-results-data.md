# DAT-002: Object Detection Output Results Data

| Field                               | Value                                  |
| ----------------------------------- | -------------------------------------- |
| Status                              | Accepted                               |
| Priority                            | Must                                   |
| Related Functional Requirements     | FUN-003                                |
| Related Security Requirements       |                                        |
| Related Non-Functional Requirements |                                        |
| Related ADR                         |                                        |
| Related Design                      | `docs/design/detection.md`             |
| Related Tests                       | `tests/...`                            |

## Data Description

物体検出機能（`FUN-003`）によって生成され、結果表示機能（`FUN-004`）で使用される、検出結果データの論理的な構造を定義する。

## Logical Fields

### Detection Results

物体検出エンジンによって生成される、検出されたオブジェクトのリスト。

| Field | Description |
| ----- | ----------- |
| `objects` | Array[Object]: 検出されたオブジェクトのリスト。各要素は以下の構造を持つ: |
| `objects[].category` | String: 検出されたカテゴリ名 |
| `objects[].confidence` | Float: 検出の信頼度スコア (0.0 - 1.0) |
| `objects[].bounding_box` | Object: 検出枠の座標情報 (`x`, `y`, `width`, `height`) |

## Constraints

* **Confidence Score**: 0.0 以上 1.0 以下であること。
* **Bounding Box**: 
    * `x`, `y` は画像の解像度範囲内（0 <= x < width, 0 <= y < height）であること。
    * `width`, `height` は正の値であること。

## Storage Requirement

* データは永続化されず、メモリ内または一時的な処理プロセス内でのみ保持される。

## Interface Requirement

* このデータは、API 経由でフロントエンドおよび外部システムに提供される。

## Ownership and Access

| Item          | Value                              |
| ------------- | ---------------------------------- |
| Owner         | System                             |
| Tenant Scope  | User                               |
| Read Access   | User, System                       |
| Create Access | System                             |
| Update Access | System                             |
| Delete Access | System                             |

## Lifecycle

| Stage   | Description |
| ------- | ----------- |
| Created | 検出実行完了時 |
| Updated | なし |
| Deleted | 検出実行返却後 |

## Retention

* データは永続化されないため、保持ポリシーは適用されない。
