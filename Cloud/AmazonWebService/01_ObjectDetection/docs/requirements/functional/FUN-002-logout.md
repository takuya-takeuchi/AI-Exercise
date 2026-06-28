# FUN-002-logout

| Field | Value |
|---|---|
| Status | Accepted |
| Priority | Must |
| Actor | Authenticated User |
| Related ADR | ADR-003 |
| Related Design | `docs/design/auth.md` |
| Related Tests | `tests/e2e/logout.spec.*` |

#### User Story

認証済みユーザーとして、アプリケーションからログアウトしたい。  
なぜなら、共有デバイスなどで自分のセッションを安全に終了させたいから。

#### Description

ユーザーは現在のセッションを終了し、アプリケーションからログアウトできる。  
ログアウト実行時、アプリケーションは保持しているすべての認証トークン（ID token, access token, refresh token）を破棄または無効化しなければならない。  
ログアウト後、ユーザーは保護されたリソースにアクセスできなくなる。  
ログアウト後のセッション管理およびトークンの無効化に関する詳細は `SEC-001-token-session-policy.md` に従う。

#### Acceptance Criteria

- ログアウトボタン（または機能）が、認証済みユーザーに対して利用可能であること
- ログアウト実行後、ブラウザやクライアントに保存されているトークンが適切に削除されること
- ログアウト後、保護されたページにアクセスしようとした場合、ログイン画面にリダイレクトされること
- ログアウト後、以前のセッションを使用してAPIリクエストを送っても拒否されること

#### Scenarios

```gherkin
Scenario: 正常にログアウトする
  Given ユーザーがログイン済みである
  When ユーザーがログアウトを実行する
  Then セッションが終了する
  And ユーザーはログイン画面にリダイレクトされる
  And ユーザーは保護されたリソースにアクセスできなくなる
```