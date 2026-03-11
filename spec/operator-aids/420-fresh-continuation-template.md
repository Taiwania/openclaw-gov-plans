# SPEC-AID-420 Fresh Continuation Template

Spec-ID: 420-FRESH-CONTINUATION  
Status: draft  
Token-Priority: low

## Purpose
提供 fresh continuation 回合的最小上下文模板，避免回灌長歷史與完整工具輸出。

## Scope
適用於：
- slim-fail 後的新 session / 新回合 continuation
- 需以 checkpoint / brief / file-first 方式續作的場景

不適用於：
- 一般 any-platform slimming-first 成功後仍可留在原 session 的場景

## Rules
- 只帶當前任務真正需要的資訊。
- 優先引用 spec / checkpoint / file path。
- 不重貼長歷史對話。
- 不回灌完整工具輸出。
- Read First 只列 1–3 份真正必要檔案。

## Template
### 1. Goal
一句話說明這個新回合要完成什麼。

### 2. Read First
只列 1–3 份最相關檔案，例如：
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/400-task-flow.md`
- `memory/context-checkpoints/<latest>.md`

### 3. Current State
用 3–6 條短句描述：
- 已完成什麼
- 目前決策是什麼
- 哪些檔案是本輪主要 artifact

### 4. Constraints
只列本輪真正重要的限制。

### 5. Next Action
明確寫出這一輪最先要做的單一步驟。

## References
- `openclaw-gov-plans/spec/workflows/400-task-flow.md`
- `openclaw-gov-plans/spec/workflows/420-session-governor.md`
- `openclaw-gov-plans/spec/workflows/425-session-switching.md`
