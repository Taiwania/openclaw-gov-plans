# Details-400 Task Flow

Doc-ID: DETAIL-400  
Status: draft  
Canonical Spec: `SPEC-400`

## Purpose
補充 task flow 工作細節。

## Scope
- 固定任務入口
- checkpoint / handoff 補充
- high-context 任務收斂

## Current State
- ops 入口與 checkpoint 腳本已存在
- task flow 已改為 slimming-first 配套

## Delta from spec
- 保留 checkpoint / file-first 補充
- 不再預設切換 session

## Decisions
- 任務流程不綁定單一 skill
- switching 移交 `SPEC-425` fallback

## Next Actions
- 收斂 slimming 導入欄位
- 避免重新引入 retire-first 語氣

## References
- `openclaw-gov-plans/spec/workflows/400-task-flow.md`
- `openclaw-gov-plans/details/workflows/410-delivery-flow.md`
