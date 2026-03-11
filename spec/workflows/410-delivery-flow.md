# SPEC-410 Delivery Flow

Spec-ID: 410  
Stable: true  
Token-Priority: medium

## Purpose
描述 canonical content、投遞適配與 delivery plan 的標準流程。

## Scope
適用於 Discord / Telegram / Web / future platforms 的摘要或結論投遞。

## Rules
- 先生成 canonical content。
- 再產生 full / short / platform variants。
- 再轉成 delivery plan。
- 互動式查詢預設 `reply-local`。
- 週期性報告預設 `broadcast`。
- 高 token 風險互動在交付前應先壓制：短答優先、避免回貼長工具輸出、避免重播長歷史。
- 高 context 風險 session 應優先從 checkpoint / 檔案續作。
- 跨平台 delivery 不應重新放大上下文。
- 靜默控制字串僅可用於明確支援該語義的內部交付路徑；不得假設 cron / announce delivery 會自動吞掉任意靜默字串。
- 若某條 delivery 路徑未明確支援靜默字串，正常不推播應以「不產生交付動作」實現，而不是輸出佔位文字。

## Interface
- `scripts/300-delivery/build_short_summary.sh`
- `scripts/300-delivery/publish_summary.sh`
- `scripts/300-delivery/build_delivery_plan.py`

## References
- 詳細版：`openclaw-gov-plans/details/workflows/410-delivery-flow.md`
