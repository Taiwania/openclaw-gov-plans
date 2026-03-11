# Details-250 Token Governance

Doc-ID: DETAIL-250  
Status: draft  
Canonical Spec: `SPEC-250`

## Purpose
補充 session slimming 治理細節。

## Scope
- any-platform warn slimming
- 25% retention
- delete gate

## Current State
- canonical 已採 any-platform slimming-first
- switching / retirement 僅作 fallback

## Delta from spec
- warn 由提醒改為 slimming 觸發點
- 保留最新 25%，舊 75% 先整理再刪除

## Decisions
- continuity 優先
- 25% 規則需保護欄位
- hard delete 需晚於驗證

## Next Actions
- 收斂 slim / verify / delete 狀態
- 收斂 continuity 驗證規則

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/details/workflows/420-session-governor.md`
