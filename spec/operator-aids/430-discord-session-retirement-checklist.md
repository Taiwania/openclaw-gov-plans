# SPEC-AID-430 Discord Session Retirement Checklist

Spec-ID: 430-DISCORD-CHECKLIST  
Status: draft  
Token-Priority: low

## Purpose
提供 Discord channel session 在高風險、需退役或 fallback switching 前的最小操作清單。

## Scope
適用於：
- Discord channel session 已高風險
- 已出現 reply instability / compaction timeout
- 已有可用 checkpoint / handoff 材料

不適用於：
- 一般 any-platform slimming-first 的正常 slim 流程
- 尚未進入 fallback switching / retire 條件的 session

## Trigger
- session context 非常高
- 曾發生 compaction timeout
- 已造成回應延遲或不穩
- 已有可用 checkpoint / handoff summary

## Checklist
1. 建立 handoff checkpoint
2. 確認 checkpoint 已包含：summary / completed / decisions / artifacts / next_steps
3. 備份 session metadata
4. 備份 transcript
5. 將活躍 session entry 移出 session store
6. 驗證 token probe 風險是否下降
7. 後續改以 spec / files / checkpoint 續作

## Rules
- 不先備份就不要直接退役。
- 本文件屬 operator aid，不取代 `SPEC-425` / `SPEC-430` / `SPEC-440`。

## References
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
