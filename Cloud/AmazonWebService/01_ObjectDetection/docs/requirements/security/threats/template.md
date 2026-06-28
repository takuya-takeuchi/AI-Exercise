# THR-XXX: <Title>

## Metadata

| Field | Value |
|---|---|
| ID | THR-XXX |
| Status | Draft / Proposed / Accepted / Rejected |
| Severity | Low / Medium / High / Critical |
| Category | Authentication / Authorization / Token / Data / Secrets / Network / Input Validation / Logging / Dependency / Other |
| Owner | TBD |
| Related Security Requirements | TBD |
| Related Functional Requirements | TBD |
| Related ADR | TBD |
| Related Design | TBD |
| Related Tests | TBD |

## Threat

どのような脅威かを簡潔に記載する。

例:

攻撃者が期限切れ、改ざん済み、または盗まれたトークンを使ってAPIにアクセスする。

## Target

この脅威の対象を記載する。

例:

* Web frontend
* Backend API
* Amazon Cognito token
* User data

## Impact

この脅威が現実化した場合の影響を記載する。

例:

* 不正なAPIアクセスが発生する
* 他ユーザーのデータにアクセスされる
* アカウントが不正利用される
* 監査ログだけでは原因追跡が難しくなる

## Mitigation

この脅威を軽減するための対策を記載する。

例:

* API側で access token の署名、有効期限、issuer、audience を検証する
* 期限切れトークンを拒否する
* ログアウト時にフロントエンド側の認証状態を破棄する
* refresh token の有効期限を明確に定義する

## Verification

対策が有効であることをどう確認するかを記載する。

例:

* 期限切れ access token を使ったAPIリクエストが拒否されることをテストする
* 改ざんされた token が拒否されることをテストする
* 権限のないユーザーが他ユーザーのデータにアクセスできないことをテストする

## Acceptance Criteria

この脅威への対策が十分と判断できる条件を記載する。

* TBD
* TBD
* TBD

## Notes

補足事項を記載する。

* TBD