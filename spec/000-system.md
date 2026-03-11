# SPEC-000 System Overview

Spec-ID: 000  
Status: draft  
Token-Priority: high

## Purpose
描述 OpenClaw 在本工作區的治理總覽、文件分工與 canonical 入口。

## Scope
適用於本工作區內的 spec、details、memory、workflow 與相關治理規格。

## Definitions
- System Spec：總體規格入口
- Module Spec：單一模組規格
- Workflow Spec：行為與流程規格
- Details：與 spec 對標的工作細節文件

## Rules
- 規格以 `openclaw-gov-plans/spec/` 為低 token 主入口。
- 一份 spec 只描述一個概念。
- 穩定編號一旦發布，不任意改號。
- 規格文件不直接承載實作碼。
- 工作細節文件存在於 `openclaw-gov-plans/details/`，但 agent 預設先讀 `openclaw-gov-plans/spec/index.md`。
- token / context 治理以 any-platform slimming-first 為主。
- switching / retirement 為 fallback。
- 所有治理型 skills 角色平行，必須共同作業。

## References
- See SPEC-100
- See SPEC-210
- See SPEC-240
- See SPEC-250
- See SPEC-400
- See SPEC-410
- See SPEC-420
