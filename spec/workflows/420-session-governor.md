# SPEC-420 Session Governor

Spec-ID: 420  
Status: draft  
Token-Priority: high

## Purpose
定義 session context 風險的監測、slimming、驗證與 fallback switching 基線。

## Scope
適用於任何交流平台上的 main session、互動 channel session、cron session 與 automation session。

## Thresholds
- warn: `>=60%`
- verify-risk: `>=70%`
- switch-candidate: `>=80%`

## Rules
- `>=60%`：立即啟動 slimming。
- `>=70%`：完成 slim verification，確認記憶落點、保護欄位與刪除資格。
- `>=80%`：若 slimming 後仍高風險，才建議切換為新 session / 新回合。
- governor 第一責任是保住同一 session continuity。
- switching 是 fallback，不是預設第一反應。
- slimming 規則必須在任何交流平台一致成立。

## Slimming Baseline
1. 抽出保護欄位
2. 保留最新 25% session 內容
3. 將舊 75% 內容做 triage
4. 完成 memory landing
5. 驗證通過後刪除舊內容

## Verification Minimum Fields
- protected_fields_ok
- latest_25_retained
- memory_landing_ok
- delete_ready
- continuity_ok

## Switching Baseline
只有符合下列條件之一時，才升級為 switching：
- slimming 後仍高於 switch-candidate
- 保護欄位無法穩定保留
- 記憶落點失敗
- 刪除驗證失敗
- 已出現 compaction / timeout / reply instability

## Legacy Rule
- retire 不再是主介入模型。
- retire / handoff 僅作 slim 失敗後的後備流程。

## Interface
- `scripts/100-ops/session_governor.sh`
- `scripts/100-ops/token_probe.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
