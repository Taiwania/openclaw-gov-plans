# Details-420 Session Governor

Doc-ID: DETAIL-420  
Status: draft  
Canonical Spec: `SPEC-420`

## Purpose
補充 governor 的 slim-first 狀態機細節。

## Scope
- any-platform warn slim
- verify
- switch fallback

## Current State
- warn 即 slim 已成 canonical
- governor 仍需補實作狀態欄位

## Delta from spec
- 補充 slim orchestration、verification 欄位與升級條件

## Decisions
- governor 第一責任是 continuity
- retire 不再是主流程

## Next Actions
- 收斂狀態機欄位
- 收斂驗證案例最小集

## References
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
