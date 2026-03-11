# Details-210 Memory

Doc-ID: DETAIL-210  
Status: draft  
Canonical Spec: `SPEC-210`

## Purpose
補充 memory landing 的工作細節。

## Scope
- slimming 後舊內容整理
- memory landing 收斂

## Current State
- canonical 結構仍為 durable / inbox / archive / daily / snapshots
- slimming 時需即時做記憶分類

## Delta from spec
- 舊內容不再預設 retire 後處理
- warn 後即進 memory landing

## Decisions
- 不建立第二套記憶系統
- 舊內容仍回到 durable / inbox / daily / file-only
- 高價值內容先落地再刪除

## Next Actions
- 收斂保護欄位
- 收斂 delete 前驗證欄位

## References
- `openclaw-gov-plans/spec/modules/210-memory.md`
- `openclaw-gov-plans/details/modules/250-token-governance.md`
