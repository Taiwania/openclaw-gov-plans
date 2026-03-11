# Details-425 Session Switching

Doc-ID: DETAIL-425  
Status: draft  
Canonical Spec: `SPEC-425`

## Purpose
補充 switching fallback 細節。

## Scope
- any-platform slim-fail → switch 條件
- handoff 最小物件

## Current State
- switching 已降為 fallback
- switching 僅在 slim-fail 場景使用

## Delta from spec
- 補充 channel-aware fallback 條件

## Decisions
- 先 slim，後 switch
- switching 不再作為 warn 主介入

## Next Actions
- 收斂 fallback 條件
- 避免重新引入 retire-first 語氣

## References
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
