# SPEC-100 Architecture

Spec-ID: 100  
Status: draft  
Token-Priority: high

## Purpose
描述 OpenClaw 在本工作區的低 token、可檢索、可維護、協作治理總體架構。

## Scope
適用於 OpenClaw 所有工作區與跨平台整合。

## Architecture
### 文件層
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

### 執行層
```text
Channel Input
  → Message Handler
  → Intent Router
  → Context Builder
     → Recent History Selector
     → SPEC Retriever
     → Memory Retriever
     → Tool Selector
     → Context Guard
  → Prompt Builder
  → LLM
  → Reply / Tool Call / Follow-up
```

## Design Principles
- 最小上下文
- 檢索優先
- 摘要優先
- 工具按需載入
- 回應穩定優先
- any-platform slimming-first
- 協作治理優先於單 skill 中心化

## Rules
- `openclaw-gov-plans/spec/` 是穩定、短版、可引用的主規格。
- `openclaw-gov-plans/details/` 只保留對標工作細節，不作為 canonical 主入口。
- Agent 預設先讀索引，再只讀必要 spec。
- 若 `spec/` 與 `details/` 不一致，以 `spec/` 為執行基線。
- `Intent Router` 先判斷任務類型，再決定 spec / memory / tools 注入量。
- `Context Guard` 應作為 slimming 前的保護層。
- 長任務狀態應優先落盤為 checkpoint / artifact / memory landing。
- session 監測、slimming、verification、delete gate 與 fallback switching 應可被獨立排程與審計。
- 治理型 skills 角色平行，必須共同作業。

## References
- See SPEC-000
- See SPEC-210
- See SPEC-240
- See SPEC-250
- See SPEC-400
- See SPEC-410
- See SPEC-420
