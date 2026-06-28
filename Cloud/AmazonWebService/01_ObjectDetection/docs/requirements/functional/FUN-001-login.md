# FUN-001-login

| Field | Value |
|---|---|
| Status | Accepted |
| Priority | Must |
| Actor | Registered User |
| Related ADR | ADR-003 |
| Related Design | `docs/design/auth.md` |
| Related Tests | `tests/e2e/login.spec.*` |

#### User Story

登録済みユーザーとして、アプリケーションにログインしたい。  
なぜなら、自分のデータを安全に管理したいから。

#### Description

ユーザーは登録済みの認証情報を使用してログインできる。  
ログイン成功後、認証済みユーザーとして保護された機能にアクセスできる。
ログイン成功後、アプリケーションは認証基盤が発行する ID token、access token、refresh token を利用して認証状態を管理する。
トークン有効期限、セッションタイムアウト、再認証条件は `SEC-001-token-session-policy.md` で定義する。

#### Acceptance Criteria

- 有効な認証情報を入力した場合、ログインできる
- 無効な認証情報を入力した場合、ログインできない
- ログイン失敗時、認証情報のどちらが間違っているかを過度に詳しく表示しない
- 未ログイン状態で保護されたページにアクセスした場合、ログイン画面に誘導される
- ログイン成功後、ユーザーは自分のデータのみ参照できる

#### Scenarios

```gherkin
Scenario: 有効な認証情報でログインする
  Given 登録済みユーザーが存在する
  When ユーザーが有効な認証情報でログインする
  Then ログインに成功する
  And ユーザーのホーム画面が表示される
```