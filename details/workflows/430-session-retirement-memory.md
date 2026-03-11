# Details-430 Retirement Memory Gate

Doc-ID: DETAIL-430  
Status: draft  
Canonical Spec: `SPEC-430`

## Purpose
補充 retirement memory gate 降級後的細節。

## Scope
- legacy retire gate
- slimming delete gate 遷移

## Current State
- retire 後記憶落點已不再是主路徑
- slim 時即做 memory landing

## Delta from spec
- retirement gate 改為 fallback
- 記憶落點檢查前移到 slim phase

## Decisions
- 記憶落點檢查保留
- 但不再作為主流程入口

## Next Actions
- 收斂 verified delete gate 關係
- 避免 retire-first 語義回流

## References
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/details/workflows/440-session-cleanup.md`
