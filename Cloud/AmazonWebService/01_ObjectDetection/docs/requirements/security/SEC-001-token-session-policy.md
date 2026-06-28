# SEC-001: Token and Session Policy

## Metadata

| Field | Value |
|---|---|
| ID | SEC-001 |
| Status | Accepted |
| Priority | Must |
| Category | Token / Session |
| Owner | TBD |
| Related Functional Requirements | FUN-001 |
| Related Non-Functional Requirements | TBD |
| Related Data Requirements | TBD |
| Related Infrastructure Requirements | TBD |
| Related ADR | ADR-003 |
| Related Design | TBD |
| Related Tests | TBD |

## Security Requirement

アプリケーションは、Amazon Cognito が発行するトークンの有効期限を適切に管理し、定義された再認証条件に基づいてユーザーのセッションを制御しなければならない。

## Background

本アプリケーションでは認証基盤として Amazon Cognito を使用する。
ユーザーの認証状態は、ID token、access token、refresh token によって管理される。
トークンの有効期限、更新、失効、再認証条件が曖昧な場合、不正アクセスや意図しない長時間ログイン状態につながる可能性があるため、本ポリシーを定義する。

## Scope

### In Scope

* 認証トークン（ID, Access, Refresh Token）の有効期限
* セッションのタイムアウト挙動
* 再認証が必要となる条件

### Out of Scope

* Cognito 自体の内部的なセキュリティ設定
* フロントエンドの UI/UX デザインの詳細

## Threats / Risks

* [THR-001-token-abuse](threats/THR-001-token-abuse.md)

## Related Threats

* [THR-001](threats/THR-001-token-abuse.md)

## Policy

| Item | Policy |
| ---- | ------ |
| ID Token Lifetime | 1 hour |
| Access Token Lifetime | 1 hour |
| Refresh Token Lifetime | 30 days |
| Session Timeout | Access Token の有効期限に準拠する。また、一定期間（例：30分間）操作がない場合の挙動を検討する。 |
| Re-authentication: Refresh Token Expiry | Refresh Token が失効している場合、ユーザーは再度ログインを行う必要がある。 |
| Re-authentication: Security Risk Detection | ログイン時と著しく異なる環境（IPアドレス、デバイス等）からのアクセスが検知された場合。 |
| Re-authentication: Sensitive Operations | パスワード変更や支払い情報の変更など、重要な操作を行う直前。 |
| Re-authentication: Admin Forced Logout | 管理者によってセッションが強制的に無効化された場合。 |

