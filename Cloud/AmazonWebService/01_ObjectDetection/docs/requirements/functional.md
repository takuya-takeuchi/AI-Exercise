# Functional Requirements

## Purpose

このドキュメントは、本プロジェクトの機能要件の入口である。

個別の機能要件は、このファイルに直接記載せず、以下のディレクトリに1要件1ファイルで管理する。

```text
docs/requirements/functional/
```

## Document Structure

機能要件は、以下の構成で管理する。

```text
docs/requirements/
├─ functional.md
└─ functional/
   ├─ template.md
   ├─ FUN-001-abde.md
   ├─ FUN-002-xxxx.md
   └─ FUN-003-yyyyy.md
```

## Requirement ID Policy

機能要件IDは `FUN-XXX` 形式とする。

例:

```text
FUN-001
FUN-002
FUN-003
```

IDは一度使用したら再利用しない。
削除または廃止された要件がある場合も、欠番として扱う。

## File Naming Policy

各機能要件ファイルは、以下の形式で命名する。

```text
FUN-XXX-short-title.md
```

例:

```text
FUN-001-login.md
FUN-002-upload-data.md
FUN-003-run-ai-analysis.md
```

ファイル名の `FUN-XXX` は、ファイル内の要件IDと一致していなければならない。

## Template Policy

すべての機能要件ファイルは、以下のテンプレートに従うこと。

```text
docs/requirements/functional/template.md
```

新しい機能要件を追加する場合は、必ず `template.md` をコピーして作成する。

例:

```bash
cp docs/requirements/functional/template.md docs/requirements/functional/FUN-004-example.md
```

## Requirement File Rules

各 `FUN-XXX-*.md` は、以下を満たす必要がある。

* 1ファイルにつき1つの機能要件のみを記載する
* ファイル名と本文中の要件IDが一致している
* `Status` を記載する
* `Priority` を記載する
* `User Story` を記載する
* `Acceptance Criteria` を記載する
* 必要に応じて `Related ADR`、`Related Design`、`Related Tests` を記載する
* 実装方法の詳細を書きすぎない
* 技術選定や設計判断はADRに分離する

## Status Policy

機能要件の状態は以下のいずれかとする。

| Status     | Meaning     |
| ---------- | ----------- |
| Draft      | 草案          |
| Proposed   | レビュー待ち      |
| Accepted   | 採用済み        |
| Deprecated | 非推奨         |
| Superseded | 他の要件に置き換え済み |
| Rejected   | 不採用         |

## Priority Policy

優先度は MoSCoW 方式で表す。

| Priority | Meaning          |
| -------- | ---------------- |
| Must     | 初期リリースに必須        |
| Should   | 重要だが、初期リリースで代替可能 |
| Could    | 余裕があれば対応         |
| Won't    | 今回は対応しない         |

## Relationship with Other Documents

機能要件は、必要に応じて以下の文書と関連付ける。

| Document                              | Purpose  |
| ------------------------------------- | -------- |
| `docs/requirements/data.md`           | データ要件    |
| `docs/requirements/security.md`       | セキュリティ要件 |
| `docs/requirements/non-functional.md` | 非機能要件    |
| `docs/requirements/infrastructure.md` | インフラ要件   |
| `docs/adr/`                           | 設計判断     |
| `docs/design/`                        | 具体設計     |
| `tests/`                              | テスト      |

## AI Instructions

AIが機能要件を作成・更新する場合は、以下に従うこと。

* `functional.md` に個別要件の本文を追加しない
* 新しい機能要件は `docs/requirements/functional/FUN-XXX-short-title.md` として作成する
* 新しい機能要件は `docs/requirements/functional/template.md` に従う
* 要件IDを重複させない
* `Acceptance Criteria` がない要件を作成しない
* 実装方法、技術選定、アーキテクチャ判断を機能要件に書きすぎない
* 設計判断が必要な場合は、関連ADRまたはADR候補を提示する
* 未決事項がある場合は、`docs/requirements/open-questions.md` に記録する
