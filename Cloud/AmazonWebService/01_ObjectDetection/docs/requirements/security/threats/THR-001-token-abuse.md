# THR-001: トークンの濫用 (Token Abuse)

## Metadata

| Field | Value |
|---|---|
| ID | THR-001 |
| Status | Accepted |
| Severity | High |
| Category | Token |
| Owner | TBD |
| Related Security Requirements | SEC-001 |
| Related Functional Requirements | FUN-001 |
| Related ADR | ADR-003 |
| Related Design | TBD |
| Related Tests | TBD |

## Threat

攻撃者が取得した有効な ID Token、Access Token、または Refresh Token を悪用して、正当なユーザーになりすまし、アプリケーションのリソースやユーザーデータに不正にアクセスする。

## Target

* Amazon Cognito token
* Backend API
* User data

## Impact

* ユーザーデータの漏洩、改ざん、または削除。
* 不正な操作によるリソースの消費や金銭的損失。
* アプリケーションの信頼性の低下。

## Mitigation

* トークンの有効期限を適切に設定し、漏洩時のリスクを最小限に抑える。
* Refresh Token の回転（Rotation）や、セッションのタイムアウト、再認証ポリシーを導入する。
* 異常なアクセスパターン（IPアドレスやデバイスの変化）を検知し、セッションを無効化する。

## Verification

* 期限切れのトークンを使用したリクエストが拒否されることを確認する。
* セッションタイムアウト後に、古いトークンでのアクセスが拒否されることを確認する。
* Refresh Token の回転が正しく機能し、古い Refresh Token が無効化されることを確認する。

## Acceptance Criteria

* トークンの有効期限がポリシー通りに適用されていること。
* セッション管理メカニズムが、不正なトークン利用を検知・遮断できること。

## Notes

* TBD
