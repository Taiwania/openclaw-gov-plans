# SPEC-250 Token Governance

Spec-ID: 250  
Status: draft  
Token-Priority: high

## Purpose
定義低 token 使用、監測、slimming 與刪除驗證基線。

## Scope
適用於長文件處理、任務上下文管理、對話歷史壓縮、任何交流平台的 session 肥胖治理與舊內容刪除驗證。

## Principles
- 不限制使用者輸入。
- 前台輸出保持自然語言。
- token 優化只在後台發生。
- continuity 優先於 retire-first。
- 瘦身優先於切換 session。

## Rules
- 長規格、工作流程、任務說明不得長駐在 system prompt。
- `Task Context` 僅按需載入，任務完成後應清除。
- 長文件首次可完整讀取，後續優先摘要、索引與必要段落。
- 對話歷史先滾動壓縮；進入 warn band 後改採 session slimming。
- 任務膨脹時，先 slim，再決定是否需要 checkpoint / handoff / switching。
- healthy / 正常監測結果預設不交付。

## Monitoring Baseline
- 日常：`<6M/day` 健康，`6M–9M/day` 正常，`9M–12M/day` 注意，`>12M/day` 應檢查 workflow
- 高強度：`12M–18M/day` 理想，`18M+` 警戒，`24M–30M` 高風險，`30M+` 失控

## Slimming Baseline
當任何交流平台上的 session 進入 warn band：
1. 啟動 slimming
2. 保留最新 25% session 內容
3. 舊 75% 內容進入整理流程
4. 高價值內容落地到 `durable` / `inbox` / `daily` / file-only
5. 驗證完成後刪除舊內容

## Platform Rule
- slimming 適用於任何交流平台，不限主 session。
- 差異只存在於回覆容器、投遞限制與平台能力，不改變主治理邏輯。

## Protected Fields
- current goal
- active constraints
- latest decisions
- unresolved blockers
- artifact paths
- pending next actions

## Intervention Order
1. 檢查是否重複全文讀取
2. 檢查 context 是否未壓縮
3. 檢查任務是否過度拆分
4. 檢查歷史 / tool output 是否重複回灌
5. 執行 slimming
6. 只有 slimming 不足時，才升級為 switching / handoff

## Delete Rule
- 舊內容不得先刪後整理。
- 刪除前必須完成 memory landing 與 verification gate。
- hard delete 可作正式目標，但不應先於流程驗證。

## Main Session Rule
若 `agent:main:main` 接近 warn band：
- 預設先 slim
- 先保住 main session continuity
- 只有 slim 失敗時才升級為 switching

## Interface
- `scripts/100-ops/token_probe.sh`
- `scripts/100-ops/token_watchdog.sh`
- `scripts/100-ops/session_governor.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/modules/210-memory.md`
- `openclaw-gov-plans/spec/modules/240-context-optimization.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
