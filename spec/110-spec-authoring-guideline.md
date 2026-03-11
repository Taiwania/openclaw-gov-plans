# SPEC-110 Spec Authoring Guideline

Spec-ID: 110  
Status: draft  
Token-Priority: medium

## Purpose
規範 spec / details / operator aids 的分工，確保命名、結構與 token 成本一致。

## Scope
適用於：
- spec / details 分層
- operator aid 放置規則
- formal spec 最小結構
- 命名、放置與瘦身規則

## Definitions
- `spec/`：正式、低 token、canonical 規格層
- `details/`：與 spec 對標的工作細節層
- operator aid：給人或 agent 快速使用的輔助文件

## Rules
以下為具體的架構分層、命名及大小等規則：

## Layering Rule
### `spec/`
適合放：core / modules / workflows / interfaces / policies / appendix

不適合放：設計備忘、Current State / Next Actions、實作追蹤、過長 SOP、milestone 文件

### `details/`
適合放：Design Intent、Current State、Next Actions、heuristics、平台差異、automation 建議

### operator aids
適合放：checklist、template、usage guide、index、playbook

## Root Placement Rule
`openclaw-gov-plans/spec/` 根目錄只保留：
- `000-system.md`
- `100-architecture.md`
- `110-spec-authoring-guideline.md`
- `index.md`
- `README.md`

其餘文件應放入：
- `modules/`
- `workflows/`
- `interfaces/`
- `policies/`
- `operator-aids/`
- `appendix/`

## Formal Spec Minimum Shape
正式 spec 建議至少包含：
- Title
- `Spec-ID`
- `Status` 或 `Stable`
- `Purpose`
- `Scope`
- `Rules` / `Flow` / `Policy` / `Baseline` 之一
- `Interface`（若有）
- `References`

## Naming Rule
- core：`spec/<id>-<name>.md`
- modules：`spec/modules/<id>-<name>.md`
- workflows：`spec/workflows/<id>-<name>.md`
- interfaces：`spec/interfaces/<id>-<name>.md`
- policies：`spec/policies/<id>-<name>.md`
- operator aids：`spec/operator-aids/<id>-<name>.md`
- appendix：`spec/appendix/<id>-<name>.md`

## Size Rule
- `spec/` 保持短版、可快速回讀。
- `details/` 指向 canonical spec，維持最小 token。

## Governance Rule
- spec 描述 OpenClaw 治理規格，不屬任何單一 skill。
- 治理型 skills 角色平行。
- token / context 治理以 any-platform slimming-first 為主；switching / retirement 為 fallback。

## References
- `openclaw-gov-plans/spec/000-system.md`
- `openclaw-gov-plans/spec/100-architecture.md`
