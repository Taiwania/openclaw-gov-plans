# SPEC-240 Context Optimization

Spec-ID: 240  
Status: draft  
Token-Priority: high

## Purpose
定義高 token / 高 context 場景的上下文優化基線。

## Scope
適用於高頻查詢、搜尋 / 抓取 / 查狀態任務，以及一般高 context 對話壓縮。

## Definitions
- reply-local：在哪裡查詢，就在哪裡回覆
- broadcast：跨平台同步投遞
- shortflow：低 token 成本的短路徑
- slimming：在同一 session 內保留近期上下文並整理刪除舊內容

## Governance Rule
- 本規格屬 OpenClaw 治理規格，不屬任何單一 skill。
- skills 提供方法與檢查點，但不高於 `spec`。

## Rules
- 預設先走 shortflow，再決定是否深查。
- 先少量搜尋，再少量抓取。
- 能用搜尋摘要回答，就不要抓全文。
- 平台差異只影響輸出裁剪，不改變核心結論。
- 互動式查詢預設 `reply-local`；週期性報告預設 `broadcast`。
- 普通對話不應載入多份 spec 或多組工具 schema。
- 長任務優先 file-first 與 slimming。
- 接近高風險區時，先縮減低價值上下文，再視需要 slim。
- compacting context 只作最後保險。

## Context Guard Baseline
縮減順序：
1. tool output
2. recent history
3. memory detail
4. spec detail
5. persona embellishment

緊縮建議：
- recent history：4 則
- memory：短摘要
- spec：1 份
- tools：僅保留必要名稱 / 用途

## Coordination Rule
- 本規格負責上下文縮減與壓縮。
- slim 觸發、驗證與 delete gate 由 `SPEC-250`、`SPEC-420`、`SPEC-440` 定義。
- switching 只作 fallback。

## Interface
- `scripts/400-search/search_flow_news.sh`
- `scripts/400-search/search_flow_game.sh`
- `scripts/400-search/search_flow_status.sh`
- `scripts/300-delivery/format_news_brief.sh`
- `scripts/300-delivery/format_game_brief.sh`
- `scripts/300-delivery/format_status_brief.sh`

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
