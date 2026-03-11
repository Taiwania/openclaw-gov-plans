# SPEC-425 Session Switching Strategy

Spec-ID: 425  
Status: draft  
Token-Priority: medium

## Purpose
定義 slimming 失敗後的 fallback switching 基線。

## Scope
適用於：
- `agent:main:main`
- 任何交流平台上的互動 channel session
- cron / automation session

不適用於：
- warn slim 成功的場景
- 單次短任務

## Rules
- switching 不是預設第一反應；只有 slimming 不足時才升級。
- handoff 僅攜帶最小必要資訊，不回灌完整 transcript。
- retire 不等於 delete；若走 fallback switching，delete 前仍需通過對應 gate。
- checkpoint / continuation brief 屬 file-first 工作記憶，不等同 durable。
- 任何交流平台都應先採 slimming-first；高頻互動管道僅在 slim 失敗後才走 channel-aware fallback。

## Escalation Baseline
只有符合下列條件之一，才建議 switching：
- slimming 後仍處於高風險區
- protected fields 無法穩定保留
- memory landing 失敗
- delete verification 失敗
- 已出現 compaction / timeout / unstable replies

## Main Session Rule
- 優先保住同 session continuity
- slim 失敗後才考慮 switching
- switching 前先抽出 checkpoint 與最小 handoff object

## Channel Session Rule
- 互動式回覆維持 `reply-local`
- 高 context 先 slim
- 只有 slim 無法收斂時，才改走 checkpoint / brief / switching

## Minimum Handoff Objects
### Continuation Brief
- Goal
- Read First
- Current State
- Constraints
- Next Action

### Context Checkpoint
- summary
- completed
- decisions
- artifacts
- next_steps

## Fallback Sequence
1. governor 觸發 slim
2. slimming 驗證失敗或風險持續升高
3. 建立 continuation brief / checkpoint
4. 新 session / 新回合承接主工作
5. 舊 session 再走 fallback memory / cleanup gate

## Interface
- `scripts/100-ops/session_governor.sh`
- `scripts/100-ops/session_retirement_guard.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/modules/210-memory.md`
- `openclaw-gov-plans/spec/modules/240-context-optimization.md`
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/430-session-retirement-memory.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
