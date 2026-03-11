# Details-410 Delivery Flow

Doc-ID: DETAIL-410  
Status: draft  
Canonical Spec: `SPEC-410`

## Purpose
補充 delivery flow 工作細節。

## Scope
- payload → delivery plan
- `reply-local` / `broadcast`
- fallback notice

## Current State
- delivery / bridge / fallback 腳本已存在

## Delta from spec
- 已收斂最小工作鏈路
- delivery plan 與 message bridge 仍可再壓縮

## Decisions
- delivery 細節集中到單一對標檔
- `web/current-session` 不走 message tool
- fallback 文本維持簡短

## Next Actions
- 固化 message call schema
- 對齊 `SPEC-320`

## References
- `openclaw-gov-plans/spec/workflows/410-delivery-flow.md`
- `openclaw-gov-plans/spec/interfaces/320-delivery-result.md`
- `openclaw-gov-plans/details/interfaces/320-delivery-result.md`
