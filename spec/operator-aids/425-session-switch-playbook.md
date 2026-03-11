# SPEC-AID-425 Session Switch Playbook

Spec-ID: 425-SWITCH-PLAYBOOK  
Status: draft  
Token-Priority: low

## Purpose
提供肥 session fallback switching、forced switch 演練、native continuation 驗證的固定操作路徑。

## Scope
適用於：
- Discord / Telegram / web / main session 出現肥胖症狀
- 想手動演練 session switching fallback
- 想驗證 checkpoint / bootstrap / continuation prompt / task brief 是否正常生成

不適用於：
- 一般 any-platform slimming-first 成功收斂的場景

## Rules
- 先 slim，後 switch。
- 不要把整段舊 transcript 餵回新 session。
- 優先讓新 session 從 checkpoint / task brief / memory hits 接手。
- forced switch 是演練與驗證入口；真正自動切換仍以 governor / threshold 為主。
- retire cleanup 一定要先通過 memory gate。

## Procedure
1. governor 評估 slim-fail
2. 產生 switch 規劃材料
3. 建立 continuation brief / checkpoint / bootstrap
4. 驗證 fresh continuation 能接手
5. 視需要執行 fallback cleanup

## Success Criteria
- switch 材料已生成
- continuation 材料已生成
- fresh continuation session 可直接續作

## References
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
