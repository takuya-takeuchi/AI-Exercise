# ADR-004: Do Not Use Custom Domain

## Status

Accepted

## Context

アプリケーションの公開にあたり、AWS Cognito のエンドポイントに対して独自ドメイン（Custom Domain）を設定するか、デフォルトの AWS 提供ドメインを使用するかを決定する必要がある。

## Decision

独自ドメインは取得・設定しない。

## Consequences

### Positive

- **コストの削減**: 独自ドメインの取得費用および管理コストを抑えることができる。
- **運用の簡素化**: DNS 設定や SSL 証明書の管理、Cognito へのカスタムドメイン設定などの追加作業が不要になる。

### Negative

- **ブランドイメージ**: デフォルトの AWS ドメイン（`cognito-idp...`）が使用されるため、プロダクトとしてのブランド統一感は低くなる。

## Alternatives Considered

### Use Custom Domain

- **Pros**: ユーザーに対して一貫したブランド体験を提供できる。
- **Cons**: ドメイン取得費用、DNS 管理、および Cognito への設定作業が必要となり、今回の目的（デモ・実験）に対してオーバーヘッドが大きい。
