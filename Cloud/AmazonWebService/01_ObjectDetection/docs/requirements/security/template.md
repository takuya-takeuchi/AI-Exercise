# SEC-XXX: <Title>

## Metadata

| Field|Value |
|---|---|
| ID | SEC-XXX |
| Status | Draft / Proposed / Accepted / Rejected |
| Priority | Must / Should / Could / Won't |
| Category | Authentication / Authorization / Token / Session / Data Protection / Secrets / Audit / Network / Dependency / Input Validation / Privacy / Compliance |
| Owner | TBD |
| Related Functional Requirements | TBD |
| Related Non-Functional Requirements | TBD |
| Related Data Requirements | TBD |
| Related Infrastructure Requirements | TBD |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Security Requirement

このセキュリティ要件を自然文で記載する。

例:

アプリケーションは、Amazon Cognito が発行するトークンに基づいて認証状態を管理し、期限切れまたは不正なトークンを使用したAPIアクセスを拒否しなければならない。

## Background

なぜこの要件が必要なのかを記載する。

例:

本アプリケーションでは認証基盤として Amazon Cognito を使用する。
ユーザーの認証状態は、ID token、access token、refresh token によって管理される。
トークンの有効期限、更新、失効、再認証条件が曖昧な場合、不正アクセスや意図しない長時間ログイン状態につながる可能性がある。

## Scope

### In Scope

この要件の対象を記載する。

* TBD

### Out of Scope

この要件に含めないことを記載する。

* TBD

## Threats / Risks

このセキュリティ要件で軽減したい脅威やリスクは、個別の Threat 文書として管理する。

Threat 文書は、以下のディレクトリに1脅威1ファイルで追加する。

```text
docs/requirements/security/threats/
```

新しい Threat を追加する場合は、必ず以下のテンプレートを起点に作成する。

```text
docs/requirements/security/threats/template.md
```

ファイル名は以下の形式とする。

```text
THR-XXX-short-title.md
```

例:

```text
docs/requirements/security/threats/THR-001-token-abuse.md
docs/requirements/security/threats/THR-002-broken-access-control.md
```

このセキュリティ要件に関連する Threat は、`Related Threats` にIDで参照する。

## Related Threats

* THR-XXX

## Policy

この要件で守るべき具体的な方針を記載する。

| Item | Policy |
| ---- | ------ |
| TBD  | TBD    |

例:

| Item                     | Policy |
| ------------------------ | ------ |
| Access token lifetime    | TBD    |
| ID token lifetime        | TBD    |
| Refresh token lifetime   | TBD    |
| Idle timeout             | TBD    |
| Absolute session timeout | TBD    |
| Token storage            | TBD    |
| Re-authentication        | TBD    |

## Acceptance Criteria

この要件を満たしたと判断する条件を記載する。

* TBD
* TBD
* TBD

例:

* 期限切れの access token を使用したAPIリクエストは拒否される
* 不正な署名の access token を使用したAPIリクエストは拒否される
* ログアウト後、アプリケーション上の認証状態は破棄される
* トークンの有効期限が設定値として明示されている
* トークン更新に失敗した場合、ユーザーは再ログインを要求される

## Verification

この要件をどのように検証するかを記載する。

| Method               | Description |
| -------------------- | ----------- |
| Automated Test       | TBD         |
| Manual Test          | TBD         |
| Code Review          | TBD         |
| Configuration Review | TBD         |
| Security Review      | TBD         |
| Monitoring / Audit   | TBD         |

## Implementation Constraints

実装時に守るべき制約を記載する。

* TBD

例:

* 機密情報をGit管理対象ファイルに直接記載しない
* セキュリティ関連の設定値は環境ごとに明示する
* 認証・認可の失敗理由をユーザーに詳細に出しすぎない
* 設計判断が必要な場合はADRに分離する

## Configuration

この要件に関連する設定値を記載する。

| Setting | Value | Environment      | Source |
| ------- | ----- | ---------------- | ------ |
| TBD     | TBD   | dev / stg / prod | TBD    |

例:

| Setting                | Value  | Environment | Source             |
| ---------------------- | ------ | ----------- | ------------------ |
| access_token_lifetime  | 1 hour | all         | Cognito App Client |
| refresh_token_lifetime | TBD    | all         | Cognito App Client |
| idle_timeout           | TBD    | frontend    | Application Config |

## Related Documents

| Document | Purpose |
| -------- | ------- |
| TBD      | TBD     |

例:

| Document                                                    | Purpose          |
| ----------------------------------------------------------- | ---------------- |
| `docs/requirements/functional/FUN-001-login.md`             | ログイン機能要件         |
| `docs/adr/ADR-XXX-use-amazon-cognito-for-authentication.md` | Cognito採用判断      |
| `docs/design/auth.md`                                       | 認証・認可の具体設計       |
| `infra/terraform/`                                          | Cognitoなどのインフラ定義 |

## Impact

### Application

* TBD

### Frontend

* TBD

### Backend / API

* TBD

### Infrastructure

* TBD

### Operations

* TBD

### User Experience

* TBD

### Cost

* TBD

## Dependencies

この要件が依存する要件、ADR、外部サービス、設定を記載する。

* TBD

## Open Questions

| ID      | Question | Owner | Due Date | Resolution |
| ------- | -------- | ----- | -------- | ---------- |
| OPN-XXX | TBD      | TBD   | TBD      | TBD        |

## Notes

補足事項を記載する。

* TBD

## AI Instructions

AIがこのセキュリティ要件を作成・更新・参照する場合は、以下に従うこと。

* セキュリティ要件を機能要件や設計書に混在させない
* 新しいセキュリティ要件は `docs/requirements/security/SEC-XXX-short-title.md` として作成する
* このテンプレートを起点に作成する
* `Security Requirement`、`Scope`、`Threats / Risks`、`Acceptance Criteria`、`Verification` を省略しない
* 技術選定やアーキテクチャ判断が必要な場合はADR候補を提示する
* 実装詳細を書きすぎる場合は `docs/design/` に分離する
* 未決事項は `Open Questions` に記載する