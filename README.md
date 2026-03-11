# openclaw-gov-plans

`openclaw-gov-plans` 是 **OpenClaw Agent 的正式治理規格書庫**。
它定義了低 Token、可檢索、可維護的治理標準，用於規範：

- 記憶系統
- 上下文最佳化
- Token 治理
- Session 瘦身
- 回覆投遞流程
- 安全與政策規則
- 規格撰寫與分層原則

本規格庫的設計目標是：

- **低 Token 讀取**
- **正式可引用**
- **結構清晰**
- **跨平台一致**
- **適合 Agent 日常調用**

## 設計原則

### 1. Spec-first
`spec/` 是唯一正式治理規格入口。
所有可執行、可引用、穩定的治理規則，都應以 `spec/` 為準。

### 2. Low-token by default
所有規格皆以低 Token 為優先，避免冗長背景與重複敘述，確保 Agent 可快速回讀。

### 3. Details as aligned support
`details/` 僅作為對標 `spec/` 的工作細節層，提供最小必要補充，不取代正式規格。

### 4. Any-platform slimming-first
Session / context 治理以 **任何交流平台皆適用的 slimming-first 模型** 為主，
`switching` / `retirement` 為 fallback，而非預設主路徑。

### 5. Collaborative governance
治理模型不屬於單一 skill。
所有治理型 skills 應為**平權協作**關係，而不是單一核心主導。

## 目錄結構

```text
openclaw-gov-plans/
├─ spec/
│  ├─ 000-system.md
│  ├─ 100-architecture.md
│  ├─ 110-spec-authoring-guideline.md
│  ├─ modules/
│  ├─ workflows/
│  ├─ interfaces/
│  ├─ policies/
│  ├─ operator-aids/
│  └─ appendix/
└─ details/
```

## 規格分層

### spec/
正式治理規格層，負責：
- canonical baseline
- 正式流程與規則
- 穩定引用入口
- 低 Token 日常讀取

### details/
工作細節層，負責：
- 對標 spec 的補充說明
- 實作細節收斂
- 差異說明
- 最小必要背景

## 收錄內容

### Core
- `SPEC-000` System Overview
- `SPEC-100` Architecture
- `SPEC-110` Spec Authoring Guideline

### Modules
- `SPEC-210` Memory System
- `SPEC-240` Context Optimization
- `SPEC-250` Token Governance

### Workflows
- `SPEC-400` Task Flow
- `SPEC-410` Delivery Flow
- `SPEC-420` Session Governor
- `SPEC-425` Session Switching Strategy
- `SPEC-430` Session Retirement Memory Gate
- `SPEC-440` Verified Old-Content Cleanup
- `SPEC-450` Token & Storage Operations
- `SPEC-460` Evolver Upstream Promotion
- `SPEC-470` Artifact Retention Prune

### Interfaces
- `SPEC-320` Delivery Result
- `SPEC-321` Token Dashboard Summary

### Policies
- `SPEC-465` Evolver Snapshot Safety Rules

### Operator Aids
- `SPEC-AID-420` Fresh Continuation Template
- `SPEC-AID-425` Session Switch Playbook
- `SPEC-AID-430` Discord Session Retirement Checklist

## 版本方向

本版本為第一版正式治理規格書，完成了以下收斂：

- 建立 `spec/` 與 `details/` 雙層治理結構
- 移除舊 `spec/` 與舊 `evolver-plans/`
- 將過渡文件、遷移計畫與舊式工作版清理出正式結構
- 重新命名與分類各規格文件
- 將治理模型統一為：
  - **any-platform slimming-first**
  - **switching / retirement = fallback**
  - **skills 平權協作**

## 適用場景

本規格庫適合用於：

- OpenClaw Agent 治理設計
- 長期運行 Agent 的文件治理
- 記憶系統與 context 管理
- Session 瘦身 / 清理 / 續作流程
- 回覆投遞與 bridge contract 設計
- 低 Token 規格庫建置參考

## 使用方式

建議讀取順序：

1. 先讀 `spec/index.md`
2. 再依任務讀取必要單一 spec
3. 若 spec 不足，再補讀對應 `details/`

建議避免：
- 一次載入多份長文件
- 將 `details/` 當作主規格入口
- 把 operator aid 誤當成正式規格

## 後續維護

後續版本可依 `SPEC-110 Spec Authoring Guideline` 持續擴充與維護。
