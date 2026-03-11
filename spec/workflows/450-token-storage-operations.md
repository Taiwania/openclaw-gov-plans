# SPEC-450 Token & Storage Operations Overview

Spec-ID: 450  
Stable: true  
Token-Priority: medium

## Purpose
統整 token 監測、session 退役、記憶落點驗證與歷史清理三條自動化流程，作為日常 operations 總覽入口。

## Scope
適用於以下自動化元件：
- daily-token-review
- token-watchdog
- session-governor
- session-retirement-memory-gate
- eligible-session-cleanup

## Rules
- operations flow 一律 file-first，不回灌長 transcript。
- retire 先於 delete。
- delete 前必須先通過 retirement memory gate。
- cleanup 採可審計、可回溯、非硬刪形式。
- 若主 session 與其他 session 同時升高，優先保護主 session 可用度。
- cron / watchdog / review 類任務在 healthy、正常、無新異常、無新變化時，預設應靜默，不主動推播。
- `ANNOUNCE_SKIP` 不得當作 cron `delivery.mode=announce` 的通用靜默字串；在該路徑中它可能被當成普通文字送出。
- 若 cron 任務需要正常靜默，應優先採 `delivery.mode=none`，並只在異常時由任務本身明確呼叫 message / sessions_send 交付摘要。
- 只有在 level 非 healthy、出現新 visibility gap、cleanup 有實際刪除、upstream 有更新/部署、或其他需要人工注意的異常時，才應推播摘要。
- 手動驗證 cron job 時，若 force run 超過 tool 等待時間，應改查 `cron runs` 與 `~/.openclaw/cron/runs/<jobId>.jsonl`；run entry 以 finished 後落盤為準。

## Operations Summary
### Daily Token Review
- 用途：日常檢查 token / context 風險
- 入口：`scripts/100-ops/token_probe.sh`
- 詳細規則：見 `SPEC-250`

### Token Watchdog
- 用途：統一輸出 token 偵測結果、visibility gap 與 suppression 建議
- 入口：`scripts/100-ops/token_watchdog.sh`
- 詳細輸出：見 `SPEC-321`

### Session Governor
- 用途：監測 session context 百分比並自動介入
- 入口：`scripts/100-ops/session_governor.sh`
- 詳細門檻：見 `SPEC-420`

### Session Retirement Memory Gate
- 用途：確認退役 session 的高價值脈絡已可回讀
- 入口：`scripts/100-ops/session_retirement_guard.sh`
- 詳細條件：見 `SPEC-430`

### Eligible Session Cleanup
- 用途：清理已通過 guard、已過緩衝期的歷史 session
- 入口：`scripts/100-ops/session_cleanup_eligible.py`
- 詳細規則：見 `SPEC-440`

## Cron Overview
- `daily-token-review`：每日 token/context 巡檢
- `token-watchdog`：每 30 分鐘輸出 token 風險與 suppression 建議
- `session-governor`：每 30 分鐘監測高 context session
- `session-cleanup-eligible`：每 6 小時清理已符合條件的歷史 session

## Reading Order
1. `SPEC-250`：token governance 原則
2. `SPEC-420`：session 自動介入
3. `SPEC-430`：記憶落點 gate
4. `SPEC-440`：清理條件與 cleanup

## Interface
- `scripts/100-ops/token_probe.sh`
- `scripts/100-ops/token_watchdog.sh`
- `scripts/100-ops/session_governor.sh`
- `scripts/100-ops/session_retirement_guard.sh`
- `scripts/100-ops/session_cleanup_eligible.py`

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/interfaces/321-token-dashboard-summary.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
- `openclaw-gov-plans/details/modules/250-token-governance.md`
