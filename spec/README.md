# Spec Usage Guide

先讀：`openclaw-gov-plans/spec/index.md`

## Low-token 調用原則
- 一次只讀必要的單一 spec；必要時再補第二份
- 優先引用 Spec-ID，而不是貼整份詳細工作文件
- 需要背景或工作脈絡時，再讀 `openclaw-gov-plans/details/` 對應工作細節文件
- 若 `spec/` 已足夠回答任務，避免再載入 `details/`

## 建議配對
- token / context 成本：`SPEC-240` + `SPEC-250`
- slimming / governor：`SPEC-250` + `SPEC-420`
- 記憶 / recall / memory landing：`SPEC-210`
- switching fallback：`SPEC-425`
- verified delete：`SPEC-440`
- 任務 checkpoint / handoff：`SPEC-400`
- delivery / cross-platform：`SPEC-410`
- 文件分層 / hygiene：`SPEC-110`

## Folder Layout
- root：`000-system.md`、`100-architecture.md`、`110-spec-authoring-guideline.md`、`index.md`、`README.md`
- `modules/`：模組規格
- `workflows/`：流程規格
- `interfaces/`：介面規格
- `policies/`：政策 / 安全規格
- `operator-aids/`：checklist / template / playbook
- `appendix/`：附錄

## Governance Rule
- `spec/` 是唯一正式治理規格入口
- `details/` 是最小 token 工作細節層
- 所有治理型 skills 角色平行，必須共同作業
- 不再預設 `evolver` 為最高位階治理核心

## Mapping
- SPEC-110 ↔ `openclaw-gov-plans/spec/110-spec-authoring-guideline.md`
- SPEC-210 ↔ `openclaw-gov-plans/details/modules/210-memory.md`
- SPEC-240 ↔ `openclaw-gov-plans/details/modules/240-context-optimization.md`
- SPEC-250 ↔ `openclaw-gov-plans/details/modules/250-token-governance.md`
- SPEC-320 ↔ `openclaw-gov-plans/details/interfaces/320-delivery-result.md`
- SPEC-400 ↔ `openclaw-gov-plans/details/workflows/400-task-flow.md`
- SPEC-410 ↔ `openclaw-gov-plans/details/workflows/410-delivery-flow.md`
- SPEC-420 ↔ `openclaw-gov-plans/details/workflows/420-session-governor.md`
- SPEC-425 ↔ `openclaw-gov-plans/details/workflows/425-session-switching.md`
- SPEC-430 ↔ `openclaw-gov-plans/details/workflows/430-session-retirement-memory.md`
- SPEC-440 ↔ `openclaw-gov-plans/details/workflows/440-session-cleanup.md`
- SPEC-450 ↔ `openclaw-gov-plans/details/workflows/450-token-storage-operations.md`
