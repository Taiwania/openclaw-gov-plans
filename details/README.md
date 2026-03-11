# Openclaw 工作細節文件 Usage Guide

先讀：`openclaw-gov-plans/spec/index.md`

## Positioning
- `spec/`：正式、穩定、低 token 主入口
- `details/`：與 `spec/` 對標的工作細節文件

## Rules
- `details/` 只在 `spec/` 不足時按需讀取
- 每份 `details` 檔案必須對標一份 `spec` 或一組同編號規格
- 每份 `details` 檔案必須維持最小 token，優先保留：
  - Purpose
  - Scope
  - Current State
  - Delta from spec
  - Decisions
  - Next Actions
  - References
- 不保留鬆散 roadmap 風格長文
- 所有治理型 skills 角色平行，必須共同作業

## Folder Layout
- root：README 與少量跨 spec 級別文件
- `modules/`：模組工作細節
- `workflows/`：流程工作細節
- `interfaces/`：介面工作細節
- `appendix/`：必要補充材料

## Governance Role Rule
- `evolver` 是治理協作者之一，不是唯一核心
- 治理規則歸 `spec/`
- 工作細節歸 `details/`
- skills 提供方法、守則、檢查點與實作參考

## Current Status
`details/` 已作為與 `spec/` 對標的工作細節層使用。
