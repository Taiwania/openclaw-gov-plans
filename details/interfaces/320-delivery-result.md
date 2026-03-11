# Details-320 Delivery Result

Doc-ID: DETAIL-320  
Status: draft  
Canonical Spec: `SPEC-320`

## Purpose
補充 delivery result / message bridge 細節。

## Scope
- payload-json → delivery plan → message calls
- result schema 回寫
- fallback notice

## Current State
- pipeline 已固定為 payload → plan → calls → message layer → result

## Delta from spec
- schema 欄位仍可再收斂

## Decisions
- delivery plan 不直接呼叫 message tool
- `web/current-session` 走當前回覆路徑
- result schema 必須跨平台重用

## Next Actions
- 固化 call schema
- 對齊 `SPEC-320` 欄位

## References
- `openclaw-gov-plans/spec/interfaces/320-delivery-result.md`
- `openclaw-gov-plans/details/workflows/410-delivery-flow.md`
