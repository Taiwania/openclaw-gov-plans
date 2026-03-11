# SPEC-400 Task Flow

Spec-ID: 400  
Stable: true  
Token-Priority: medium

## Purpose
描述固定任務與互動式查詢的標準工作流。

## Scope
適用於安全檢查、更新檢查、查詢 / 搜尋、摘要生成等流程。

## Rules
- 每個固定任務應有單一入口腳本。
- 先做檢查，再收斂結果，再生成摘要。
- 高頻查詢優先走 shortflow。
- 舊流程在新流程驗證完成後應移除。
- 長任務若跨越多回合，應建立 context checkpoint。
- checkpoint 後的續作應優先回讀檔案摘要，而非重貼完整歷史。

## Standard Long-Task Pattern
1. 接收任務
2. 先過 suppression gate：限制 recent history、避免重貼舊 tool output、避免一次展開多份 SPEC
3. 執行 shortflow / 初步檢查
4. 若任務延長或輸出增大，建立 context checkpoint
5. 後續回合以 checkpoint + 產出檔案為主繼續
6. 完成後再生成對外摘要 / 回覆

## High-Context Session Continuation SOP
當舊 session 已過肥或出現 compaction / timeout 風險時：
1. 停止把舊 session 當主要上下文來源
2. 建立 handoff checkpoint
3. 記錄已完成、決策、產出檔案、下一步
4. 改由新回合 / 新 thread / 新 session 續作
5. 僅讀 checkpoint 與必要檔案

## Discord High-Risk Session Retirement SOP
當 Discord channel session 已高風險且明顯影響回應穩定度時：
1. 先建立 handoff checkpoint
2. 備份 session metadata 與 transcript
3. 將該 session 從活躍 session store 移出
4. 後續改以 checkpoint + spec / files 續作
5. 若需要恢復歷史，可從 retired backup 回讀，不直接恢復為活躍上下文
6. 若要刪除歷史以節省儲存，先確認 checkpoint 與記憶落點已建立，再進入 cleanup

## Main Session Slimming Rule
當 `agent:main:main` 已接近高 context 區間時：
1. 先建立 main-session handoff checkpoint
2. 後續優先修改 spec / files，而不是持續依賴長對話脈絡
3. 下一批大型工作優先在較新的續作回合展開

## Session Governor Flow
當 session context 自動監測啟動時：
1. `>=60%`：提醒控制 context 成長
2. `>=70%`：建立 continuation brief
3. `>=80%`：建議 retire 該 session，並改由新續作回合承接
4. 任何 level 都不得以回灌完整 transcript 作為主要續作方式

## Interface
- `scripts/100-ops/run_and_summarize_checks.sh`
- `scripts/100-ops/healthcheck_wrapper.sh`
- `scripts/100-ops/update_status_wrapper.sh`
- `scripts/100-ops/session_governor.sh`
- `scripts/400-search/search_flow_news.sh`
- `scripts/400-search/search_flow_game.sh`
- `scripts/400-search/search_flow_status.sh`

## References
- 詳細版：`openclaw-gov-plans/details/workflows/400-task-flow.md`
