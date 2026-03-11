# SPEC-430 Session Retirement Memory Gate

Spec-ID: 430  
Status: draft  
Token-Priority: medium

## Purpose
描述 retire / switching fallback 路徑下的記憶落點檢查；本規格已降級為後備流程，不再是所有高 context session 的主路徑。

## Scope
適用於：
- slimming 失敗後的 switching / retire 流程
- 已 handoff 的長任務 session

不適用於：
- 一般 warn slim 流程
- 已可在同 session 內完成 continuity 的場景

## Rules
- retirement gate 不再是所有高 context session 的預設必經路徑。
- 只有當 slim 失敗、必須 switching / retire 時，才進入本 gate。
- retire 不等於立即刪除。
- 刪除前至少要滿足：
  1. 已存在可回讀的 checkpoint / continuation brief
  2. 高價值摘要已落到 `memory/daily`、`memory/inbox` 或 `memory/durable` 之一
- 若只有 transcript，尚未有 checkpoint 或記憶落點，不得直接刪除。

## Delete Eligibility
符合下列條件才可標記為 fallback delete candidate：
- `checkpoint_ok = true`
- `imported_to_memory = true`

## Recommended Flow
1. slim 失敗
2. 啟動 switching / retire fallback
3. 建立 handoff checkpoint / continuation brief
4. 將高價值摘要寫入 `daily`、`inbox` 或 `durable`
5. 執行 retirement guard 驗證
6. 驗證通過後，再進入 fallback cleanup / delete 流程

## Interface
- `scripts/100-ops/session_retirement_guard.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
