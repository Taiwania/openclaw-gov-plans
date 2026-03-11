# SPEC-470 Artifact Retention & Prune

Spec-ID: 470  
Stable: draft  
Token-Priority: medium

## Purpose
控制 checkpoint、retirement / cleanup audit、以及已標記刪除的 session 殘留檔案數量，降低磁碟占用與人類維護負擔。

## Scope
適用於：
- `memory/context-checkpoints/` 內的時間戳 artifact
- `memory/archive/session-cleanups/`
- `memory/archive/session-retirements/`
- 已標記刪除或 reset 的 session 殘留檔
- retired backups

不適用於：
- durable / inbox / daily 正式記憶本體
- 固定索引檔
- 工作版 prune 觀察與操作備忘

## Policy
- artifact 遺忘策略應以 `MEMORY.md` 的記憶分類與衰減方向為主，不另建互相衝突的 retention 體系。
- 採 forgetting policy，不用固定單一天數；最長保留不得高於 30 天。
- 預設映射：low value → 7 天、medium value → 14 天、high value → 30 天。
- 超過各自 retention 的生成型 artifact 應進入 prune。
- 穩定索引檔不刪：
  - `token-dashboard-summary.md`
  - `token-dashboard-summary.json`
  - `evolver-upstream-state.json`

## Value Baseline
### Low Value
對應 `scratch` / 臨時產物：
- 一般時間戳報告
- 重複巡檢產物
- 已可由 summary 取代的中間檔

### Medium Value
對應 `episodic`：
- checkpoint
- watchdog / session-governor / visibility 報告
- 一般 cleanup / retirement 中間記事

### High Value
對應 `project` / `policy` 候選：
- filename 或內容含 `retirement` / `cleanup` / `promotion-flow` / `force-run-note`
- 含決策、eligible-for-delete、deployed、cleanup audit 等訊號

## Rules
- medium value 刪除前，先寫短摘記到 prune review，再執行 `rm`。
- high value 刪除前，先寫 prune review，再額外寫一筆短 note 到 `memory/daily/`。
- 若內容屬長期規則 / 專案決策，應優先整理進對應 spec 或 durable memory，再執行 `rm`。
- 可重建資訊優先留在檔案或 prune review，不直接灌入 durable。

## Operation
- 預設使用 `--mode forgetting`
- 先 dry-run，再 `--apply`
- prune review 應保持簡短
- prune review / audit 落到 `memory/archive/prune-reviews/`

## Interface
- `scripts/100-ops/prune_old_artifacts.py`
- `scripts/100-ops/promote_high_value_artifact_note.py`

## References
- `openclaw-gov-plans/spec/modules/210-memory.md`
- `openclaw-gov-plans/spec/workflows/440-session-cleanup.md`
- `openclaw-gov-plans/spec/workflows/450-token-storage-operations.md`
