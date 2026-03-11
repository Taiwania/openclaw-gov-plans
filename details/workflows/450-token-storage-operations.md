# Details-450 Token & Storage Operations

Doc-ID: DETAIL-450  
Status: draft  
Canonical Spec: `SPEC-450`

## Purpose
補充 token / storage 操作鏈細節。

## Scope
- slim / delete / memory landing 串接

## Current State
- 操作鏈已由 retire / cleanup / prune 改為 slim / verify / delete

## Delta from spec
- slim 成為 token 與 storage 的共同入口

## Decisions
- storage 釋放不再依賴 retire-first
- slim 是主要操作起點

## Next Actions
- 收斂 slim verify delete 狀態鏈
- 避免重新引入 retire-first 操作語氣

## References
- `openclaw-gov-plans/spec/workflows/450-token-storage-operations.md`
- `openclaw-gov-plans/details/modules/250-token-governance.md`
