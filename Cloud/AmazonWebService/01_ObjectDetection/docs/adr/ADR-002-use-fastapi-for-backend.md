# ADR-002: Use FastAPI for Object Detection Backend

## Status

Accepted

## Context

物体検出機能をどのようにして提供するかを決定する必要があります。

## Decision

物体検出機能を提供するバックエンドサーバとして FastAPI を採用します。

## Consequences

- シンプルかつ高速なAPIを提供できます。
- Pythonを使用するため、既存の物体検出フレームワークをそのまま搭載・統合することが容易になります。
