# SPEC-440 Verified Old-Content Cleanup

Spec-ID: 440  
Status: draft  
Token-Priority: medium

## Purpose
定義 slimming 完成後的舊內容刪除驗證基線。

## Scope
適用於：
- slimmed old content
- 已完成 memory landing 與 continuity 驗證的舊內容刪除
- retire fallback 後的 cleanup

## Rules
- cleanup 不再只處理 retired session；也處理 slimming 後的舊內容。
- 舊內容不得在未驗證前直接刪除。
- 刪除前至少需滿足：
  - `memory_landing_ok = true`
  - `protected_fields_ok = true`
  - `continuity_ok = true`
  - `delete_ready = true`
- `agent:main:main` 可進行舊內容 slimming cleanup，但不得破壞 continuity。
- archive rename 不再是正式主路徑；若仍存在，視為 legacy safety fallback。
- cleanup audit 必須落盤。

## Recommended Flow
1. governor 觸發 slim
2. 保留最新 25% + 保護欄位
3. 舊內容完成 memory landing
4. 執行 verification gate
5. 驗證通過後刪除舊內容
6. 若驗證失敗，停止刪除，必要時升級為 switching / retire fallback

## Legacy Rule
- `archive rename` 可暫留，但目標是移除。
- retire-first cleanup 屬待淘汰流程。

## Interface
- `scripts/100-ops/session_cleanup_eligible.py`
- `scripts/100-ops/session_retirement_guard.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/spec/modules/210-memory.md`
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
