# Spec Index

本索引供 AI / Agent 低 token 成本引用使用。

## Core
- SPEC-000 System Overview
- SPEC-100 Architecture
- SPEC-110 Spec Authoring Guideline

## Modules
- SPEC-210 Memory System
- SPEC-240 Context Optimization
- SPEC-250 Token Governance

## Workflows
- SPEC-400 Task Flow
- SPEC-410 Delivery Flow
- SPEC-420 Session Governor
- SPEC-425 Session Switching Strategy (fallback)
- SPEC-430 Session Retirement Memory Gate (fallback)
- SPEC-440 Verified Old-Content Cleanup
- SPEC-450 Token & Storage Operations Overview
- SPEC-460 Evolver Upstream Promotion

## Policies
- SPEC-465 Evolver Snapshot Safety Rules

## Interfaces
- SPEC-320 Delivery Result
- SPEC-321 Token Dashboard Summary

## Operator Aids
- SPEC-AID-420 Fresh Continuation Template
- SPEC-AID-425 Session Switch Playbook
- SPEC-AID-430 Discord Session Retirement Checklist

## Appendix
- SPEC-900 Glossary

## Task-oriented Entry
- 想控制整體 token / context 成本 → 讀 `SPEC-240` + `SPEC-250`
- 想處理 session 肥胖與 slimming → 讀 `SPEC-250` + `SPEC-420`
- 想調整記憶規則 / recall / triage / memory landing → 讀 `SPEC-210`
- 想處理 slimming 失敗後的 switching fallback → 讀 `SPEC-425`
- 想處理 fallback retirement gate → 讀 `SPEC-430`
- 想處理 verified old-content delete → 讀 `SPEC-440`
- 想調整任務流程 / checkpoint / handoff → 讀 `SPEC-400`
- 想調整回覆投遞 / cross-platform delivery → 讀 `SPEC-410`
- 想調整 delivery result / bridge contract → 讀 `SPEC-320`
- 想處理 snapshot promotion 前的安全門檻 → 讀 `SPEC-465`
- 想調整文件分層 / 命名 / hygiene → 讀 `SPEC-110`
- 想看總體架構 / 治理分工 → 讀 `SPEC-100`

## Usage
- 一次只讀必要的單一 spec，必要時再補第二份。
- 優先讀 `openclaw-gov-plans/spec/`，不要先讀 `details/`。
- 若需要工作背景、歷史決策或落地待辦，再讀 `openclaw-gov-plans/details/` 對應文件。
