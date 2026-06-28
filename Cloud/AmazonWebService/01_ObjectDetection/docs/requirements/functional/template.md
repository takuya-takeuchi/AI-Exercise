## FUN-XXX: <機能名>

| Field | Value |
|---|---|
| Status | Draft / Proposed / Accepted / Rejected |
| Priority | Must / Should / Could / Won't |
| Actor | <利用者または外部システム> |
| Related ADR | ADR-XXX |
| Related Design | `docs/design/xxx.md` |
| Related Tests | `tests/...` |

### User Story

<Actor>として、<やりたいこと>したい。  
なぜなら、<得たい価値>だから。

### Description

<機能の説明を書く。実装方法は書きすぎない。>

### Acceptance Criteria

- <完了条件1>
- <完了条件2>
- <完了条件3>

### Scenarios

```gherkin
Scenario: <代表的なシナリオ>
  Given <前提>
  When <操作またはイベント>
  Then <期待結果>
```