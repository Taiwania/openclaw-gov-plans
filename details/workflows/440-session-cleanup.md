# Details-440 Session Cleanup

Doc-ID: DETAIL-440  
Status: draft  
Canonical Spec: `SPEC-440`

## Purpose
補充 verified old-content cleanup 細節。

## Scope
- slimming 後舊內容刪除
- cleanup legacy 降級

## Current State
- cleanup 已轉向驗證後刪除
- archive rename 僅剩 legacy 安全帶

## Delta from spec
- cleanup 對象已由 retired session 擴展為 slimmed old content

## Decisions
- hard delete 要晚於驗證
- cleanup 必須依賴 slim verification

## Next Actions
- 收斂 verified delete workflow
- 補 continuity regression 檢查點

## References
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
