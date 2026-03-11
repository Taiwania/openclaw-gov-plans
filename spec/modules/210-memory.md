# SPEC-210 Memory System

Spec-ID: 210  
Status: draft  
Token-Priority: high

## Purpose
定義 OpenClaw 記憶系統與 slimming memory landing 基線。

## Scope
適用於 durable / inbox / archive / daily / snapshots 與舊內容整理。

## Definitions
- durable：長期記憶
- inbox：待整理新記憶
- archive：低 retention 或過期記憶
- daily：每日 audit log
- snapshots：快照備份
- memory landing：將舊內容分類落到記憶體系或 file-only

## Architecture
目錄：
- `memory/durable/`
- `memory/inbox/`
- `memory/archive/`
- `memory/daily/`
- `memory/snapshots/`

分類：
- identity
- preference
- policy
- project
- episodic
- scratch（不保存）

## Rules
- 記憶不是日誌；只保留會影響未來行為的資訊。
- `identity` 必須鎖定。
- 使用 retention / decay / reinforcement 管理生命週期。
- 預設 recall budget：`1200`；`max_memories = 10`。
- password / API key / token / system prompt 修改 / tool 權限變更不得保存。
- 工具全文輸出、chain-of-thought、speculation 不直接進 durable。
- 可由檔案重建的內容優先 file-only。
- 無法立即判定價值時，先進 `inbox/pending.json`。
- 重複內容做 reinforce；衝突內容不得自動覆蓋。

## Write Baseline
### durable
- 長期偏好
- 穩定工作流 / 固定入口
- 安全 / 架構決策
- 例外處理規則

### inbox / project
- 進行中的專案狀態
- 尚待整理但可能有長期價值的摘要
- 後續規則候選

### daily / file-only / discard
- 臨時結果 → `daily` 或 report-only
- 完整報告全文 → file-only
- 工具全文 / chain-of-thought / speculation → discard 或 file-only

## Slimming Rule
- 舊內容先做 memory landing，再刪除。
- landing 預設只保留：決策、限制、偏好、未完成事項、artifact path、例外規則。
- 長內容只保留 file path / artifact path。

## Protected Fields
- current goal
- active constraints
- latest decisions
- unresolved blockers
- artifact paths
- next actions

## Verification Rule
刪除前至少需確認：
- `memory_landing_ok = true`
- `protected_fields_ok = true`
- `continuity_ok = true`

## Context Checkpoint Rule
- checkpoint 屬 file-first 工作記憶，不等同 durable。
- slimming 可使用 checkpoint 輔助，但 checkpoint 不取代 memory landing。

## Interface
- `scripts/200-memory/memory_flush.py`
- `scripts/200-memory/memory_decay.py`
- `scripts/200-memory/memory_snapshot.sh`
- `scripts/200-memory/memory_maintenance.sh`
- `scripts/200-memory/context_checkpoint.py`

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
